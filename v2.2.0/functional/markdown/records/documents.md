# Documents

#### 1. Introduction

The Documents tab shows every supporting document that has been added to a record, in one place. Users no longer need to open each notification, declaration or correction to find the documents attached to it.

***

#### 2. Feature overview

##### Core capabilities

* **One list for the whole record:** All supporting documents added to the record are shown together, whichever action added them (for example, a notification, a declaration or a correction).
* **Full history for each document:** Each document shows the action that added it, the user who added it, the date and time, and the location (office) where it was added.
* **Clear states:** The tab tells the user whether documents are loading, whether the record has no documents, or whether they are offline, so an empty screen is never mistaken for a record with no documents.

***

#### 3. What is shown for each document

* **Action:** The action that added the document (for example, Declare or Correct record).
* **User:** The user who performed that action.
* **Date and time:** When the action was performed.
* **Location:** The office or location where the action was performed.

Documents also still appear on the **Record** tab, as supporting documents for each notification and declaration.

***

#### 4. States of the Documents tab

* **Loading:** While the documents are being fetched, the tab shows a loading indicator. It does not show an empty list until loading has finished.
* **No documents:** If the record has no supporting documents, the tab says so, instead of showing a blank panel.
* **Offline:** The Documents tab needs an internet connection. Supporting documents are large files that are fetched when needed and are not stored for offline use. When the user is offline, the tab shows an offline message instead of a list, so users don't think the record has no documents. When the connection returns, the documents load as usual.

***

#### 5. Who can see the Documents tab

Access to the Documents tab is controlled by the `record.documents.read` scope. Roles without this scope don't see the Documents tab, or the links to it from the Audit history.

<figure><img src="../../../.gitbook/assets/document.png" alt=""><figcaption></figcaption></figure>
