# Roles and scopes

Each user has an assigned role. A role determines which actions the user can take. Scopes are the mechanism that grants users access to perform role-specific actions. Learn [more about scopes here](how-to-configure-scopes.md)

At a high level, a scope has two properties:

* **Type** — which action the user can take with the scope (e.g. `record.create`, `record.read`, `user.create`).
* **Options** — the limitations under which the action can be performed (e.g. a user can only search birth events that took place in their administrativeArea: `{ type: 'record.search', options: { event: ['birth'], placeOfEvent: 'administrativeArea' } }`).

A user is always assigned to a location. The location's position in the administrative hierarchy determines the jurisdiction the scope grants. Learn [how to configure place of event](../administrative-hierarchy/how-to-configure-place-of-event.md).\
\
**Example 1: Jurisdiction based on administrative area** `{ placeOfEvent: 'administrativeArea' }`&#x20;

<figure><img src="../../../../.gitbook/assets/Screenshot 2026-05-11 at 15.12.06.png" alt=""><figcaption></figcaption></figure>

The dotted lines illustrate jurisdiction. An `administrativeArea` scope covers the administrative area itself, all locations within it, and all descending areas.

\
**Example 2: Jurisdiction based on location** — `{ placeOfEvent: 'location' }`

<figure><img src="../../../../.gitbook/assets/Screenshot 2026-05-14 at 13.57.27.png" alt=""><figcaption></figcaption></figure>

A location scope limits the user to a single location. For example, users in District Hospital A with scope `{ type: 'record.read', placeOfEvent: 'location' }` will only see events from District Hospital A. Events from District Hospital B and C would only be visible with the `{ placeOfEvent: 'administrativeArea' }` option.



**Example 3: Different roles directly under country**

<figure><img src="../../../../.gitbook/assets/Screenshot 2026-05-14 at 14.17.03.png" alt=""><figcaption></figcaption></figure>

In cases such as an embassy, it is safer to create a separate role with more limited scopes. If the same roles are reused, locations outside the country will inherit the same jurisdiction as HQ Office by default.


## Status-based edit rights

A `record.edit` scope can be limited to records in certain statuses with the `status` option. The user can then edit a record only while it is in one of those statuses. A `record.edit` scope without `status` matches records in every status.

```ts
// Edit notified and declared records
{ type: 'record.edit', options: { status: ['NOTIFIED', 'DECLARED'] } }

// Edit only notified records that the user notified
{ type: 'record.edit', options: { notifiedBy: 'user', status: ['NOTIFIED'] } }
```

This lets a role that sends incomplete records, such as a health official, go back and edit only the records it notified, without being able to change records that are already declared.

{% hint style="info" %}
Before v2.2, roles that fill in only part of the form were sometimes given `record.declare` as well, so that their users could complete or change records later. Use a `record.edit` scope limited to `status: ['NOTIFIED']` instead. A role can no longer hold both `record.notify` and `record.declare` for the same event (see below).
{% endhint %}

The `status` option works on every record scope except `record.create`, `record.declare` and `record.notify`. Learn [how record scope options map to event declaration](how-record-scope-options-map-to-event-declaration.md).

## Scope combinations that are rejected

OpenCRVS checks the roles when it loads them. A role that breaks one of these rules is rejected:

1. **`record.notify` together with `record.declare` for the same event.** A role either notifies an event or declares it, not both. Remove one of the two scopes.
2. **`record.notify` together with a `record.edit` that can match `DECLARED` records of the same event.** Limit that `record.edit` to `status: ['NOTIFIED']`. A `record.edit` without `status` matches every status, so it is rejected too, also when it has `notifiedBy: 'user'`.
3. **`record.notify` for an event that has no `NOTIFY` action configured.** Add a `NOTIFY` action to the event, or remove the event from the scope. An event counts as having a `NOTIFY` action when any version of its configuration has one.

A scope also must not name an event ID that is not configured.

A scope without the `event` option applies to all events. For example, a `record.notify` without `event` needs a `NOTIFY` action on every event, and it conflicts with any `record.declare` the role holds.

These roles are rejected:

```ts
// Rule 1: notify and declare for birth
{
  id: 'HOSPITAL_CLERK',
  scopes: defineScopes([
    { type: 'record.notify', options: { event: ['birth'] } },
    { type: 'record.declare', options: { event: ['birth'] } }
  ])
}

// Rule 2: record.edit has no status, so it also matches DECLARED records
{
  id: 'HOSPITAL_CLERK',
  scopes: defineScopes([
    { type: 'record.notify', options: { event: ['birth'] } },
    { type: 'record.edit', options: { event: ['birth'], notifiedBy: 'user' } }
  ])
}
```

When roles break these rules:

* The events service does not start. The error names each role and each problem, for example:

  ```
  Invalid roles:
  - Role 'HOSPITAL_CLERK': record.notify and record.declare are both granted for events: birth. A role can notify or declare an event, not both.
  ```
* The data seeder reports each role that breaks them.

### Catch invalid roles early

Wrap the roles in `src/api/roles/roles.ts` with `defineRoles` from `@opencrvs/toolkit/roles`. It runs the same checks when the country configuration loads the roles, so a country configuration with invalid roles does not start:

```ts
import { defineScopes } from '@opencrvs/toolkit/scopes'
import { defineRoles, Roles } from '@opencrvs/toolkit/roles'
import { eventConfigs } from '@countryconfig/events'

const roles: Roles = [
  // ...
]

export default defineRoles(roles, eventConfigs)
```

You can also run the check in a unit test, so that invalid roles fail CI before you deploy:

```ts
import { describe, expect, it } from 'vitest'
import { defineRoles } from '@opencrvs/toolkit/roles'
import { eventConfigs } from '@countryconfig/events'
import roles from './roles'

describe('roles', () => {
  it('passes the role checks', () => {
    expect(() => defineRoles(roles, eventConfigs)).not.toThrow()
  })
})
```

## Example: a hospital clerk who notifies births and edits only notified records

A hospital clerk sends birth notifications with the information available at the hospital. A registration agent later completes and declares the record. The clerk can correct the records they notified until the record is declared, and cannot change it after that.

1. Make sure the birth event has a `NOTIFY` action.
2. Give the role `record.notify` for birth, and no `record.declare` for birth.
3. Give the role `record.edit` for birth limited to `status: ['NOTIFIED']`. Add `notifiedBy: 'user'` so that the clerk edits only the records they notified.

```ts
{
  id: 'HOSPITAL_CLERK',
  scopes: defineScopes([
    { type: 'workqueue', options: { ids: ['assigned-to-you', 'recent', 'pending-updates'] } },
    { type: 'record.search', options: { event: ['birth'], placeOfEvent: 'location' } },
    { type: 'record.create', options: { event: ['birth'], placeOfEvent: 'location' } },
    { type: 'record.read', options: { event: ['birth'], placeOfEvent: 'location' } },
    { type: 'record.notify', options: { event: ['birth'], placeOfEvent: 'location' } },
    {
      type: 'record.edit',
      options: { event: ['birth'], placeOfEvent: 'location', notifiedBy: 'user', status: ['NOTIFIED'] }
    }
  ])
}
```

Once a registration agent declares the record, its status is `DECLARED`, so the clerk's `record.edit` no longer matches it.
