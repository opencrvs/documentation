# Integration architecture

### 1. Introduction

OpenCRVS Core is designed to be country-agnostic. It does not know how a country sends SMS, which National ID system it uses, or what business rules apply when a birth is declared. Instead, Core is built to communicate with **one well-known peer**: the country configuration package (referred to here as _country config_).

Country config is owned, maintained and customised by each country. It is the bridge between Core and:

* Notification providers (SMS, email)
* National ID and other government registries
* Payment providers
* Reporting and statistics systems
* Any other third-party system the country needs to integrate with

```mermaid
flowchart LR
  User[Field agent / Registrar] --> Core[OpenCRVS Core]
  Core <-->|signed HTTP requests| CountryConfig[Country config package]
  CountryConfig <--> SMS[SMS / Email provider]
  CountryConfig <--> NID[National ID system]
  CountryConfig <--> Other[Other 3rd-party systems]
  ThirdParty[External system] -.->|discouraged| Core
  ThirdParty -->|preferred| CountryConfig
```

> **Golden rule:** third-party systems should never call OpenCRVS Core APIs directly. They should always go through country config, which acts as the country's integration and policy layer.

### 2. How Core talks to country config

For every meaningful event that happens inside Core, Core sends an HTTP request to country config. This covers two broad categories:

#### 2.1 Notification and account events

These are events where country config is given the opportunity to **act on behalf of the country** without changing the outcome of the event in Core. Examples include:

* A user requests login and a 2FA code needs to be delivered
* A user is created and needs to receive credentials
* A registrar action needs to trigger an outbound notification

Core does not know how to send an SMS or email. It simply emits the event to country config, and country config decides whether to send the code via SMS, email, a national notification gateway, or something else entirely.

#### 2.2 Action triggers (interceptable events)

These are events tied to the lifecycle of a record — for example, _birth declared_, _birth registered_, _death certified_. Country config may **intercept** these events, perform additional work (such as validating against a National ID database), and then approve or reject the original action. See #action-interception below.

***

### 3. Webhook reliability

Integrations across government systems are rarely perfectly available, so Core treats every outbound call to country config as a request that **must eventually succeed**.

* Core retries the request to country config until it receives a `2xx` response. Any other status code, or a network error, is treated as a transient failure and retried.
* For requests originating from a user action in the UI, the request **does not leave the user's outbox** until Core has fully processed the event end-to-end. This means a field agent working offline, or one whose request is blocked behind a slow integration, will see the action remain in their outbox until it is durably accepted.
* Country config endpoints should therefore be designed to be **idempotent**. Country config may receive the same event more than once and must produce the same outcome.

```mermaid
sequenceDiagram
  participant User
  participant Core
  participant CC as Country config

  User->>Core: Submit action (from outbox)
  loop until 2xx
    Core->>CC: POST event
    CC-->>Core: non-2xx or network error
  end
  CC-->>Core: 2xx
  Core-->>User: Remove from outbox
```

### 4. How core and country config trust each other

#### 4.1 Signed requests

Core signs each request that it sends to country config. Country config verifies the signature with the public key that core publishes, and rejects requests without a valid signature. Thus, only core can read the configuration and call the triggers of country config.

To call back into core, country config uses its own integration client. For the setup, see [Action triggers](../guides/configuration/action-triggers/README.md).

#### 4.2 Integrations declared in country config

Country config declares the integrations that connect to core, for example MOSIP, and the scopes of each integrating system. Core reads this list and makes an integration client for each of them.

The deployment makes the secret of each integration and gives it directly to the integrating system. Core keeps only a hash of the secret. For the steps, see [Create a client](../guides/configuration/integrations/create-a-client.md).

***

### 5. Action interception

Some events — typically registration-lifecycle actions — can be intercepted by country config. Interception lets a country attach domain-specific validation or processing to an action without modifying Core.

When Core dispatches an interceptable event, the action is recorded in Core as a **pending action** and held there until country config resolves it. While pending:

* The action exists in Core but its effects are not yet applied
* Core continues to be the source of truth for the action's state
* Country config may take as long as it needs to coordinate with external systems

Once country config acknowledges the event with a `2xx`, Core informs the user that the action has been safely received by the backend. From the user's point of view the submission is done — their outbox can clear. Whether and when the record reappears in a workqueue depends on how country config eventually resolves the pending action:

* **Approve** — the action's effects are applied and the record moves forward in its lifecycle.
* **Reject** — the action is marked rejected and the record returns to an appropriate workqueue for follow-up.

Country config can resolve the action immediately in its response (`200` approves, `400` rejects) or answer `202` and resolve it later. A later approval or rejection must be made with country config's own integration client holding the `record.action.accept` or `record.action.reject` scope — never with a user's token. Core also applies these rules:

* The user who requested the action is unassigned from the record when country config answers `202`.
* A pending action cannot be resolved while any user is assigned to the record.
* Only a pending action of the matching type can be approved or rejected.

Together these keep the requester and the approver separate: whoever requests an action cannot also approve it.

```mermaid
sequenceDiagram
  participant User
  participant Core
  participant CC as Country config
  participant NID as External system (e.g. National ID)

  User->>Core: Trigger action (e.g. Declare birth)
  Core->>Core: Record pending action
  Core->>CC: POST event (interceptable)
  CC-->>Core: 2xx (acknowledged)
  Core-->>User: Acknowledged — safe to clear outbox

  CC->>NID: Validate / register
  NID-->>CC: Result

  alt Validation passes
    CC->>Core: Approve pending action
    Core->>Core: Apply action (record progresses)
  else Validation fails
    CC->>Core: Reject pending action
    Core->>Core: Mark rejected (returns to a workqueue)
  end
```

This pattern lets countries plug arbitrary business logic and external dependencies into the registration lifecycle without forking Core.

### 6. Country config calling back into Core

Country config frequently needs to read or write data in Core — for example, to enrich a record before approving it, or to fetch contextual information before sending a notification. It does this through Core's standard APIs, with an **integration client token**. The integration client is one that a National System Admin made in the admin UI, or one that country config declares (see section 4.2). An integration client token is **required** for approving or rejecting a pending action.

***

### 7. Why third parties should not call Core directly

Country config is more than a webhook receiver — it is the **trust and policy boundary** for the country's deployment of OpenCRVS. Several things follow from this:

* **Security boundary.** Core is designed to be generic and country-neutral. Country-specific authorization, allow-listing, audit, and data-shaping decisions belong in country config. Letting third parties hit Core directly bypasses all of that.
* **Single integration surface.** When all external systems route through country config, the country has one place to upgrade contracts, swap providers, add logging, or respond to incidents.
* **Decoupling from Core upgrades.** Core's internal APIs evolve. Country config insulates third parties from those changes by exposing a stable, country-owned contract.
* **Consistent behaviour with interception.** Many third-party interactions correspond to interceptable events. Routing them through country config keeps the approve/reject lifecycle coherent.

Even when a third party needs to read Core data, the recommended pattern is to expose a country-config endpoint that fetches from Core (using an integration client token) and returns a shaped, authorised response.

```mermaid
flowchart LR
  TP[3rd-party system]
  CC[Country config]
  Core[OpenCRVS Core]

  TP -->|country-defined API| CC
  CC -->|integration client token| Core
  TP -. discouraged direct call .-> Core
```

### 8. Summary

* Core's only integration peer is country config.
* Every Core-side event is dispatched to country config over HTTP, with retries until a `2xx` response is received; user-originated actions stay in the outbox until fully processed.
* Country config can extend behaviour (notifications, account events) and intercept registration actions, holding them as pending in Core until approved or rejected.
* Core signs each request to country config, and country config rejects requests without a valid signature.
* Country config declares the integrations that connect to core. The deployment gives each secret directly to the integrating system, and core keeps only a hash of it.
* Country config calls Core using an integration client token. Approving or rejecting a pending action always requires an integration client with `record.action.accept` / `record.action.reject`.
* Third parties should always integrate through country config, never directly with Core.
