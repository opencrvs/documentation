# Create a client

#### Introduction

In order to interoperate with OpenCRVS' via APIs, you must create a system client.

You can create a system client to perform record search & event notifications from a health system via the National System Administrator UI.

You can also declare clients with the scopes that they need in your country configuration, without the UI. See [Process of creation via the country configuration](#process-of-creation-via-the-country-configuration) below.

The option to create clients for managing Locations, Importing Legacy Records or integrating with Citizen Portals via the UI has been deprecated for security reasons in 2.0, as these clients are extremely powerful.

Docs will be updated in this section by Aug 2026 to include information on the creation of those types of client.

<figure><img src="../../../../.gitbook/assets/Screenshot 2023-01-11 at 11.34.03.png" alt=""><figcaption></figcaption></figure>

***

#### Process of creation via the UI

Click **+ Create client**

You will see a modal overlay where you can select the type of client you wish to create. The business functionality available for each client is explained in subsequent pages in this section of our documentation.

**The type of client you create is important and can only perform API requests associated with the business functionality relevant to that type.** A Record Search client is not authorized to perform an Event Notification for example.

You must give each client a unique name.

{% hint style="info" %}
From OpenCRVS **2.2**, only a user can make a client. The page calls `integrations.create` (`POST /integrations`) on the events service with the token of the National System Administrator. A system client gets `403 FORBIDDEN`, even when it has the `integration.create` scope.
{% endhint %}

When you click "Create", you will be shown the authentication details for the client along with a SHA Secret used to sign, encrypt, decrypt and verify the authenticity of payloads.

{% hint style="warning" %}
**You must copy these keys now! The Client Secret will never be displayed to you again and it cannot be retrieved from our database as it is encrypted. It can only be refreshed in the UI.**
{% endhint %}

<figure><img src="../../../../.gitbook/assets/Screenshot 2023-01-11 at 11.35.15.png" alt=""><figcaption></figcaption></figure>

6\. You can manage existing clients by using the **3 dots** menu after the client has been created. You can **reveal the Client ID and SHA Secret keys** at any time and **refresh the Client Secret** to create a new one by selecting "**Reveal Keys**".

{% hint style="warning" %}
When you refresh a Client Secret, the old secret will no longer work for authentication.
{% endhint %}

You can also temporarily "**Deactivate**" and "**Enable**" a client or alternatively "**Delete**" it.

<figure><img src="../../../../.gitbook/assets/Screenshot 2023-01-11 at 11.35.35.png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" %}
All client behaviour is audited and is ultimately the personal responsibility of the National System Administrator of OpenCRVS that created the client. Protect citizen data and do not expose access unnecessarily, as you may be in breach of local privacy laws.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/Screenshot 2023-01-11 at 11.34.39.png" alt=""><figcaption></figcaption></figure>

***

#### Process of creation via the country configuration

{% hint style="info" %}
Available in this form from OpenCRVS **2.2**. From 2.0.1 to 2.1, the country configuration made its clients in the system ready trigger: `/triggers/system/ready` in 2.0 and `/trigger/system/ready` in 2.1. See the v2.1 documentation for that version. To upgrade, see [Version upgrades](../../version-upgrades.md).
{% endhint %}

A client that you make in the UI gets only the permissions of its type. Some integrations need a different set of permissions. For example, a national ID system can register birth and death records with its own authority. Declare such an integration in your country configuration.

Give each integration its own client. Do not let it use the access token of the user who started the call. The reason is the audit trail. When a client authenticates as itself, the history of a record shows the actions of that client under its own name. If the integration uses the token of a registrar, you cannot see the difference between the integration and the registrar.

The Integrations list shows a declared client with the label "Managed by country config". A National System Administrator can see its client id and its SHA secret with **Reveal keys**. They cannot refresh its secret, deactivate it, activate it or delete it. To change a declared client, change your country configuration or your deployment.

**1. Declare the integration**

Your country configuration declares its integrations on the `GET /config/integrations` route. Only core must be able to call this route. To make sure of this, set `auth: 'core'` on it. See [Action triggers](../action-triggers/README.md). The reference country configuration (`packages/countryconfig-template`) routes it to `declaredIntegrationsHandler` in `src/api/integration/declared.ts`:

```typescript
// src/index.ts
server.route({
  method: 'GET',
  path: '/config/integrations',
  handler: declaredIntegrationsHandler,
  options: {
    auth: 'core',
    tags: ['api', 'integration'],
    description:
      'Returns the integrations that this country configuration declares. Events makes a system client for each one.'
  }
})
```

Add each integration to the `INTEGRATIONS` array. The array never has a secret. Read the client id of each integration from the environment. The deployment gives country config the variable `<NAME>_INTEGRATION_CLIENT_ID` for each integration (see step 2). Events refuses an item whose client id is not a valid UUID, and then changes no client.

The example below reads `MOSIP_INTEGRATION_CLIENT_ID`. The deployment sets this variable only when MOSIP is in the `integrations` list. Make the variable a required UUID. If MOSIP is not in the list, country config does not start, and the error names the variable:

```typescript
// src/environment.ts, in the cleanEnv(...) call
MOSIP_INTEGRATION_CLIENT_ID: uuid(),

// src/constants.ts
export const MOSIP_INTEGRATION_CLIENT_ID = env.MOSIP_INTEGRATION_CLIENT_ID
```

If some environments do not deploy the integration, use `uuid({ default: undefined })` and make `clientId` `string | undefined`. If the variable is not set, the value is `undefined`, and the handler leaves out the integration. If it is set, it must still be a valid UUID.

Country config gets the id and the secret of its own client as `COUNTRY_CONFIG_CLIENT_ID` and `COUNTRY_CONFIG_CLIENT_SECRET`.

```typescript
// src/api/integration/declared.ts
import { encodeScope, Scope } from '@opencrvs/toolkit/scopes'
import {
  COUNTRY_CONFIG_CLIENT_ID,
  MOSIP_INTEGRATION_CLIENT_ID
} from '@countryconfig/constants'

interface IntegrationConfig {
  name: string
  scopes: Scope[]
  clientId: string
}

export const INTEGRATIONS: IntegrationConfig[] = [
  // The client of country config itself, for its calls to core
  {
    name: 'Country config',
    scopes: [{ type: 'organisation.read-locations' }],
    clientId: COUNTRY_CONFIG_CLIENT_ID
  },
  {
    name: 'MOSIP',
    scopes: [
      { type: 'record.action.accept', options: { event: ['birth', 'death'] } },
      { type: 'record.action.reject', options: { event: ['birth', 'death'] } },
      { type: 'record.read', options: { event: ['birth', 'death'] } }
    ],
    clientId: MOSIP_INTEGRATION_CLIENT_ID
  }
]

export function declaredIntegrationsHandler() {
  return INTEGRATIONS.flatMap(({ name, scopes, clientId }) =>
    clientId ? [{ name, clientId, scopes: scopes.map(encodeScope) }] : []
  )
}
```

The route returns a list. Each item has this shape:

| Parameter  | Type      | Description                                                  |
| ---------- | --------- | ------------------------------------------------------------ |
| `name`     | string    | The name of the client. The Integrations list shows it       |
| `clientId` | UUID      | The client id. Events finds the system client by this id     |
| `scopes`   | string\[] | Encoded scopes (see below)                                   |

**Scopes**

Scopes are passed as encoded strings in query-string format: `type=<scope type>&<option>=<value>,<value>`. For record permissions the option is `event`, listing the event identifiers declared in your event configuration — `birth`, `death`, `tennis-club-membership` and so on. For example, `type=record.register&event=birth,death`. Rather than writing these strings by hand, define scopes as objects and encode them with `encodeScope` from `@opencrvs/toolkit/scopes`, as in the example above.

The available record scope types are:

| Scope type                      | Grants the integration the ability to                                           |
| ------------------------------- | ------------------------------------------------------------------------------- |
| `record.search`                 | Search for records                                                              |
| `record.create`                 | Create a new record                                                             |
| `record.read`                   | Read a record                                                                   |
| `record.declare`                | Submit a complete declaration                                                   |
| `record.notify`                 | Submit an incomplete notification                                               |
| `record.edit`                   | Edit a declared record                                                          |
| `record.reject`                 | Send a record back for updates                                                  |
| `record.archive`                | Archive a record                                                                |
| `record.unarchive`              | Unarchive a record                                                              |
| `record.review-duplicates`      | Review records flagged as potential duplicates                                  |
| `record.register`               | Register a record                                                               |
| `record.print-certified-copies` | Print certified copies                                                          |
| `record.request-correction`     | Request a correction to a registered record                                     |
| `record.correct`                | Apply a correction to a registered record                                       |
| `record.revoke-registration`    | Revoke a registered record                                                      |
| `record.reinstate-registration` | Reinstate a revoked record                                                      |
| `record.unassign-others`        | Unassign a record assigned to another user                                      |
| `record.custom-action`          | Perform a custom action                                                         |
| `record.action.accept`          | Accept a pending action after the country configuration returned `202`          |
| `record.action.reject`          | Reject a pending action after the country configuration returned `202`          |

`record.action.accept` and `record.action.reject` are how an integration confirms an asynchronous action — for example, MOSIP accepting a registration once the national ID has been issued. The scope of the action itself (such as `record.register`) does not allow confirming it, so a client that only confirms needs `record.action.accept` (and `record.action.reject` if it rejects) plus `record.read`, not `record.register`. You can declare these clients only in the country configuration, as this section shows. The Integrations page cannot create them. See [Action confirmation](../action-triggers/action-confirmation.md).

{% hint style="danger" %}
Never grant `record.action.accept` or `record.action.reject` to a user role. A caller that can both request an action and confirm it does not need the country configuration to register a record. OpenCRVS does not enforce this — grant these scopes only to integrations.
{% endhint %}

{% hint style="danger" %}
Grant only the scopes the integration genuinely needs. A client that can register records is as powerful as a registrar, and the caution above about client behaviour being the responsibility of the National System Administrator applies here too.
{% endhint %}

**2. Give the integration its credentials**

The deployment makes the client id and the secret of each integration. Country config does not get the secret of an integration. Only the service that logs in as the integration gets it.

In the values of the `opencrvs-services` chart, add each integration to the `integrations` list. The name can have only capital letters, digits and underscores. `pnpm environment:init` in your infrastructure repository asks for these names and writes the list for you. See [Create a GitHub environment](../../installation/deploy-set-up-a-server-hosted-environment/create-a-github-environment/README.md).

```yaml
integrations:
  - name: MOSIP
    secretName: mosip-integration-client
    clientId: ''      # generated when empty
    clientSecret: ''  # generated when empty
```

For each integration, the chart makes a Kubernetes Secret with the name `secretName`. The Secret has the keys `<NAME>_INTEGRATION_CLIENT_ID` and `<NAME>_INTEGRATION_CLIENT_SECRET`. If `clientId` or `clientSecret` is empty, the chart generates the value. The client of country config is always there. By default, its Secret is `countryconfig-integration-client` and its keys start with `COUNTRYCONFIG_`. Do not add `COUNTRYCONFIG` to `integrations`.

{% hint style="warning" %}
On a later deploy, the chart reads the Secret that exists and does not change it. A change to `clientId` or `clientSecret` in the values has no effect after the first deploy. To replace a secret, delete its Secret and deploy again. If `clientId` is empty in the values, the chart also generates a new client id. To keep the client id, set `clientId` in the values before you deploy again. Then restart country config and the service that logs in as the integration. Country config reads `<NAME>_INTEGRATION_CLIENT_ID` only when it starts, and the deploy does not restart it.
{% endhint %}

On each deploy, the chart also writes the SHA-256 hash (in hex) of each secret to the Secret `integration-secret-hashes`. Events mounts this Secret as a folder and reads the file at `INTEGRATION_SECRET_HASHES_PATH`. The file maps each client id to the hash of its secret. Kubernetes updates the file when the Secret changes, so events uses a new hash without a restart.

The service that logs in as the integration reads the client id and the secret from the Secret of the integration. For example, the `opencrvs-mosip` chart gives mosip-api the keys of `mosip-integration-client` as `OPENCRVS_CLIENT_ID` and `OPENCRVS_CLIENT_SECRET`. See [MOSIP Deployment](mosip-deployment.md).

**3. Events makes the system client**

Events reads `GET /config/integrations` when it starts, and then 60 seconds after each read ends. For each declared integration that has a hash in the hash file, events makes or updates a system client. So a change takes effect without a restart of events.

* If the hash file does not have the hash of a declared integration, events does not make or update its client. Events logs an error.
* If the country configuration no longer declares an integration, or the hash file no longer has its hash, events disables its client. Events does not delete the client, because the audit log refers to it.
* If `INTEGRATION_SECRET_HASHES_PATH` is not set, or the file does not exist, events makes no declared client and disables none. Events logs a warning.
* If one item in the list is not valid, events changes no client. Events logs an error.
* If the hash file is not valid JSON, or a hash in it is not valid, events changes no client. Events logs an error.
* If the country configuration has no `GET /config/integrations` route (`404`), events changes no client.
* If a client that a user made in the UI has the same client id, events does not change that client. Events logs an error.

An environment that you upgrade from 2.1 has the clients that `/trigger/system/ready` made. When the country configuration declares the client id of such a client, events takes it over. See [Version upgrades](../../version-upgrades.md).

**4. Authenticate as the integration**

The integration exchanges its client id and secret for an access token, the same as a client that you make in the UI. See [Authenticate a client](authenticate-a-client.md).

***

#### Integration audit log

Every operation a system client performs is recorded in its own audit log. A user whose role has the `integration.audit.read` scope can read it through the `integrations.audit` endpoint of the events service. The scope is separate from `integration.create`, so read-only oversight can be granted on its own. It takes no options: system clients have no office or administrative area, so access is always national.

```typescript
import { defineScopes } from '@opencrvs/toolkit/scopes'

defineScopes([{ type: 'integration.audit.read' }])
// ['type=integration.audit.read']
```

**Request**

`GET https://gateway.<your_domain>/events/integrations.audit?input=<url-encoded JSON>` with a user's `Authorization: Bearer <token>` header, for example `input={"id":"2fd153ab-86c8-45fb-990d-721140e46061","count":20}`.

| Parameter   | Type   | Description                                                                                          |
| ----------- | ------ | ---------------------------------------------------------------------------------------------------- |
| `id`        | UUID   | The client id of the integration                                                                     |
| `skip`      | number | Optional. Number of entries to skip. Default `0`                                                     |
| `count`     | number | Optional. Page size, `1`–`100`. Default `10`                                                         |
| `timeStart` | string | Optional. ISO 8601 date-time including an offset, e.g. `2026-05-01T00:00:00+02:00`. Bare dates are refused |
| `timeEnd`   | string | Optional. Same format as `timeStart`                                                                 |

**Response**

`{ "results": [...], "total": <number> }` — the operations the client performed, newest first. An unknown client id returns `404`.

The log shows only what the client itself did. Who created, deactivated or re-keyed an integration is recorded in the audit log of the administrator who did it.

{% hint style="info" %}
The endpoint is closed to system clients entirely — an integration cannot read any audit log, including its own. Assign `integration.audit.read` to a user role in your country configuration's `roles.ts` before using it.
{% endhint %}
