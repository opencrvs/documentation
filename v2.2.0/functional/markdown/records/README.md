# Records

### Overview

The **Records** section focuses on the lifecycle and structure of individual event records in OpenCRVS.

It is organised into the following pages:

* **Record data** —describes the underlying data model for a record, including form data vs action metadata, how Notify uses its own notification form while Declare, Edit and Correct operate on the event's declaration form, and how each record stays linked to the form version it was created under.
* **Statuses** — explains the record status model (for example, Draft, Notified, Declared, Archived, Registered, Revoked), including which actions move a record between statuses and how status is used in workqueues and search.
* **Flags** — covers flags as additional workflow markers (for example, pending-attestation, correction-requested, sealed) that complement status when a new status is not needed.
* **Documents** — describes the Documents tab, which lists every supporting document added to a record together with the action, user, date and location that added it.
* **Certificates** — describes how registered records produce certificates and certified copies from configured templates, and how those outputs relate to the underlying record data and status.
* **Verifiable Credential** — explains how a registered record can produce a verifiable credential (VC), how it links back to the source record, and how it can be verified.
* **Sealed records** — explains how especially sensitive records can be sealed, so they stay in the registry but are hidden from search and shown in a masked form to users who aren't allowed to see them. Access is controlled through search and read scopes that include sealed records.
* **Audit** — describes how every action on a record is written to the audit log, including who did what, where, and when, and how this supports accountability, investigations, and quality improvement.

These pages together show how OpenCRVS treats each event record as a journaled, auditable history from first notification through registration, correction, and output.
