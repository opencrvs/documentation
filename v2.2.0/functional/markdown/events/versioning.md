# Versioning

### Overview

An event’s configuration can change over time while every record keeps the configuration that was in force when it was created. Countries can therefore update forms and rules when the law changes, without breaking or rewriting the records already in the system.

Civil registration law is not static. A new act may add a mandatory field to a birth declaration, retire a question, or change a validation rule from a set commencement date. Records created before that date were captured lawfully under the old rules. They must still display, validate and be corrected under those rules for as long as they exist.

OpenCRVS handles this with **dated versions** of an event’s configuration:

* A country can define several versions of the same action, each with the date it takes effect.
* When a user starts an action, OpenCRVS picks the version in force at that moment and records it on the record.
* Wherever the declaration is later shown or edited, OpenCRVS uses that recorded version, not the latest one.

The same idea, a permanent record with a dated history, also applies to locations. See <a href="https://documentation.opencrvs.org/functional/markdown/workflows/administrative-structure/lifecycle-and-versioning" target="_blank">Lifecycle & Versioning</a> for how administrative areas and offices are versioned.

### Versions and effective dates

| Term                             | Meaning                                                                                                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Version                          | One dated configuration of an action, for example the Declare action of a birth event. An action can have several versions.                                            |
| Effective from (`effectiveFrom`) | The date a version comes into force. A version with no date counts as in force from the beginning of time, which is how a configuration with a single version behaves. |
| Effective version                | The version in force at a given moment: the one with the latest effective-from date that is not after that moment.                                                     |
| Stamped version                  | The effective version recorded on a record when an action is started. It stays with the record for its lifetime.                                                       |

Countries set up versions in their own event configuration. OpenCRVS checks them when the configuration loads and rejects it if two versions of the same action start on the same date, if an action has more than one undated version, or if the undated version is not listed first.

### How the effective version is chosen

When a user starts an action, OpenCRVS uses the newest version of that action that is already in force. It judges this at the moment the action is started, using the server’s clock rather than the user’s device.

Three rules follow from this:

* **The start date decides, not the submission date.** A draft keeps the version it started with, even if it is submitted after a new version comes into force.
* **Future versions wait.** A version dated in the future can be loaded early, but it is ignored until its date arrives.
* **The undated version covers the past.** It applies to everything started before the first dated version.

**Example: a new birth registration law in Farajaland.** Farajaland is the OpenCRVS example country. Its birth Declare action has three versions:

* **v1** (undated): the original birth declaration form.
* **v2**, effective from 1 January 2027: a new Birth Registration Act makes the mother’s national ID mandatory.
* **v3**, effective from 1 July 2027: adds a question on who attended the birth. The country deploys it in March 2027, well before that date.

| Declaration started | Submitted      | Version used | Why                                                                                                                |
| ------------------- | -------------- | ------------ | ------------------------------------------------------------------------------------------------------------------ |
| 31 December 2026    | 4 January 2027 | v1           | It was started before v2 came into force. The submission date does not matter, so the mother’s ID is not required. |
| 1 January 2027      | 1 January 2027 | v2           | v2 is in force from the start of 1 January. The mother’s ID is required.                                           |
| 15 April 2027       | 15 April 2027  | v2           | v3 is already deployed but not yet in force, so it is ignored.                                                     |
| 1 July 2027         | 2 July 2027    | v3           | v3 is in force, so the birth attendant question is asked.                                                          |

<img src="../../../.gitbook/assets/version resolution · 3 versions, 3 declarations.png" alt="version resolution · 3 versions, 3 declarations" width="672">

Each declaration keeps the version it was stamped with, even after a later version comes into force.

Effective-from dates are expected to be read in the country’s local time zone rather than UTC, because legislation usually takes effect at local midnight.

### What is pinned and what is not

A record’s declaration stays on its stamped version, but the list of actions a user can take on the record always follows the current configuration.

| Fixed to the record’s stamped version                                                               | Always follows the current configuration                                      |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| The declaration form: its fields, labels and page layout                                            | Which actions are offered on the record                                       |
| Validation rules for the declaration’s fields                                                       | The fields of a new action’s own form, such as the correction request details |
| Conditions that read a field captured by an earlier action (they use that action’s stamped version) | Search filters and results                                                    |

Because the version is stamped when the action starts, a draft begun before a configuration change is completed on its original version, even if it is submitted after the change.

An action added to the configuration after a record was created is offered on that record. For example, a new custom action introduced in 2027 can be used on a 2025 birth record.

### Effect on existing records

Publishing a new version never changes a record that already exists. Each record keeps showing and validating its declaration as it was configured on the day it was started.

* **Fields and labels:** a record shows the fields and labels of its stamped version. Fields added in later versions are hidden on older records.
* **Validation:** a field that was optional in the record’s version does not block a correction after it became mandatory in a later version.
* **Removed fields:** values captured in a field that a later version removed still display on the record.
* **Drafts in progress:** keep the version they started with (see above).

If a record’s stamped version has been deleted from the configuration, the record should show a clear error rather than an empty form. Countries should never delete a version that records already use.

### Corrections and other actions on older records

A correction on an older record uses two versions at once: the current configuration for the correction’s own fields, and the record’s stamped version for the declaration being corrected.

**Example.** A birth was declared in November 2026 under v1, when the father’s national ID was optional. In January 2027, v2 makes it mandatory. In March 2027 a registration agent corrects the child’s name on that record:

1. The correction request form (reason, supporting documents, requester) comes from the current configuration.
2. The declaration being edited is shown as v1, with v1’s labels and validation.
3. The missing father’s ID does not block the correction, because it was optional under v1.

The same rule applies to any action whose conditions or validations read a field captured by another action: they use the version stamped on the action that captured the field.

See <a href="https://documentation.opencrvs.org/functional/markdown/workflows/actions" target="_blank">Actions</a> for how corrections work in general.

### Audit and visibility

The version a declaration was created under is shown in the record overview and in the record’s audit history. Registrars, auditors and support staff can therefore see which rules applied to a record without checking dates by hand.

See <a href="https://documentation.opencrvs.org/functional/markdown/records/audit" target="_blank">Audit</a> for what else the audit history records.

### Example scenarios

**A new law adds a mandatory field.** A new act requires the mother’s national ID on every birth declaration from 1 January 2027. The country adds a v2 of the Declare action, effective from that date, with the field set as required. Declarations started before 1 January 2027 keep v1 and never ask for the field. Declarations started on or after that date must include it.

**A question is retired.** A country stops collecting the informant’s occupation. In the new version the field is removed. New declarations no longer show it, and older records still display the occupation they captured.

**A change is scheduled ahead of time.** A ministry announces a rule change three months before it commences. The country deploys the new version straight away with the commencement date as its effective-from date. Nothing changes for users until that date, then new declarations switch over automatically.

#### Guidance for country implementation teams

* **Date versions to the law.** Set each effective-from date to the legislation’s commencement date, and agree it in writing with the registrar general’s office.
* **Never delete a version in use.** Old records depend on it. Add a new version instead of editing or removing an old one.
* **Deploy early.** Load future-dated versions before the commencement date, so offline devices have synced them in time.
* **Test both sides of the date.** Before go-live, create, view and correct records on the old version and the new one.
* **Train staff.** Explain to registration agents why older records may show different fields from new ones.
