# Toolkit

`@opencrvs/toolkit` is the library and command-line tool for building OpenCRVS country configurations. It exposes typed builders and helpers for defining events, forms, conditional logic, deduplication rules, and advanced search.

To set up a new country configuration, you do not need to install the toolkit directly. Run:

```bash
npm create @opencrvs/countryconfig@latest <project-name>
```

A new country configuration already has the toolkit as a dependency. Use the toolkit version that matches your OpenCRVS Core version, for example toolkit 2.2.x with OpenCRVS Core 2.2:

```bash
npm install @opencrvs/toolkit@2.2
```

When you upgrade OpenCRVS, upgrade the toolkit first. Type errors show the configuration changes that the new version needs before you deploy.

## Modules

Import each part of the toolkit from its own entry point:

| Import path                              | Purpose                                                                                                                                                                     |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@opencrvs/toolkit/events`               | Event configuration: [`defineConfig`](configuration/README.md), field types, action types, flags, and the `field()` and `user` helpers for [conditionals](conditionals.md). |
| `@opencrvs/toolkit/events/deduplication` | Rules that find [duplicate records](deduplication.md): `field`, `and`, `or` and `not`.                                                                                      |
| `@opencrvs/toolkit/conditionals`         | Conditionals that show, enable or validate form fields, for example `defineFormConditional`, `not`, `or` and `never`.                                                       |
| `@opencrvs/toolkit/scopes`               | Scopes that give permissions to users, for example `defineScopes` and `encodeScope`.                                                                                        |
| `@opencrvs/toolkit/roles`                | User roles: [`defineRoles`](#defineroles) and the `Role` and `Roles` schemas.                                                                                               |
| `@opencrvs/toolkit/authentication`       | Token helpers, for example `getUserId` and `getTokenPayload`.                                                                                                               |
| `@opencrvs/toolkit/request-signing`      | `coreRequestAuth`, a Hapi auth strategy that verifies signed requests from OpenCRVS Core, and `createTestCoreKey` for tests.                                                |
| `@opencrvs/toolkit/api`                  | [`createClient`](api-client.md), a typed tRPC client for the events API.                                                                                                    |
| `@opencrvs/toolkit/application-config`   | Configuration of the application, the client and the login page: `defineApplicationConfig`, `defineClientConfig` and `defineLoginConfig`.                                   |
| `@opencrvs/toolkit/notification`         | User notifications: `TriggerEvent`, `Recipient`, `parseUserEventTrigger` and `triggerUserEventNotification`.                                                                |
| `@opencrvs/toolkit/telemetry`            | `sendTelemetry(report)`, which sends a telemetry report to the OpenCRVS status service.                                                                                     |

***

#### `defineRoles`

Parses the roles and validates them against the event configurations with `validateRoles`. It throws an error that names each role and each problem when:

* A scope names an event ID that is not configured.
* A role has `record.notify` and `record.declare` for the same event.
* A role has `record.notify` and a `record.edit` that can match `DECLARED` records for the same event.
* A role has `record.notify` for an event that has no `NOTIFY` action.

OpenCRVS Core runs the same checks when it loads the roles. See [Roles and scopes](../../guides/configuration/users/roles-and-scopes.md) for the rules.

**Signature**

```ts
function defineRoles(roles: Roles, eventConfigs: VersionedEventConfig[]): Roles
```

**Example — validate the roles at startup**

```ts
import { defineRoles, Roles } from '@opencrvs/toolkit/roles'
import { eventConfigs } from '@countryconfig/events'

const roles: Roles = [
  // ...
]

export default defineRoles(roles, eventConfigs)
```

***

## CLI

The package installs the `opencrvs` command. Run `opencrvs <command> --help` to see the options of a command.

| Command                                          | Purpose                                                                                                                                                                                   |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `opencrvs upgrade`                               | Upgrades the country configuration in the current directory one minor version, for example `npx @opencrvs/toolkit@2.2 upgrade`. See [Version upgrades](../../guides/version-upgrades.md). |
| `opencrvs verify-endpoints [country-config-url]` | Checks a running country configuration: required endpoints, token checks on notification endpoints and translations.                                                                      |
| `opencrvs environment <subcommand>`              | Manages deployment environments from the infrastructure repository: `init`, `upgrade`, `update-workflows` and `users`.                                                                    |
