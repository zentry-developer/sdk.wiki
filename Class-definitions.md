# Zntry.PublicApi.Dto

## Class: ContactRef
### Summary
*(No summary provided)*

### Constructors
#### ContactRef(System.String)
*(No summary provided)*
- **Parameters:**
  - `id`: *(No description provided)*

### Properties
- **Id**  
  *(No summary provided)*

- **SignerRoles**  
  If the contact should sign the document, the required role from the definition should be added.  
  Example: Student (the contact must sign as a student; if underaged, the legal guardians will sign on the student's behalf).

- **DocumentRoles**  
  Recipient (the contact will receive the document; only applies when required).

---

## Class: Contact
### Summary
*(No summary provided)*

### Constructors
#### Contact(System.String, System.String)
*(No summary provided)*
- **Parameters:**
  - `id`: *(No description provided)*
  - `name`: *(No description provided)*

### Properties
- **Group**  
  *(No summary provided)*

- **Update**  
  *(No summary provided)*

- **NationalId**  
  *(No summary provided)*

- **DateOfBirth**  
  *(No summary provided)*

- **Email**  
  *(No summary provided)*

- **Name**  
  *(No summary provided)*

### Methods
#### ComputeHash
*(No summary provided)*  
**Returns:** *(No description provided)*

#### IsEqualTo(Zntry.PublicApi.Dto.Contact)
*(No summary provided)*
- **Parameters:**
  - `contact`: *(No description provided)*  
**Returns:** *(No description provided)*

---

## Class: ContactRelation
### Summary
Describes the relation between two contacts.  
Should be read like this: The Contact is related to contact as type.  
Example: John is related to Bill as Father, which means that John is the father of Bill.

### Constructors
#### ContactRelation(System.String, System.String, System.Collections.Generic.IList{System.String})
*(No summary provided)*
- **Parameters:**
  - `contactId`: *(No description provided)*
  - `isRelatedToContactId`: *(No description provided)*
  - `asType`: *(No description provided)*

### Properties
- **ContactId**  
  The contact for which the relationship is seen from.

- **IsRelatedToContactId**  
  The contact which the "ContactId" is related to.

- **AsType**  
  The type/types which describe the relationship.  
  Available types: legal-guardian

---

## Class: DocumentOrder
### Summary
The entity created based on a document order request. The entity provides a status, the final document, and data for the document.

### Properties
- **Id**  
  *(No summary provided)*

- **Created**  
  *(No summary provided)*

- **Document**  
  Will be null until the status is Completed.

- **Data**  
  Will be null until the status is Completed.

- **Status**  
  Pending = 1, Declined = 2, Completed = 3.

- **DocumentOrderDefinitionId**  
  The original document order definition.

---

## Class: DocumentOrderDefinition
### Summary
The definition for a document order.

### Constructors
#### DocumentOrderDefinition(System.Guid, System.String, System.Collections.Generic.IList{System.String}, System.Collections.Generic.IList{System.String}, System.Collections.Generic.IList{Zntry.PublicApi.Dto.SubjectDefinition}, System.Collections.Generic.IList{System.String}, System.Collections.Generic.IList{Zntry.PublicApi.Dto.DataFieldDefinition})
*(No summary provided)*
- **Parameters:**
  - `id`: *(No description provided)*
  - `name`: *(No description provided)*
  - `signerRoles`: *(No description provided)*
  - `documentRoles`: *(No description provided)*
  - `subjects`: *(No description provided)*
  - `mergeFields`: *(No description provided)*
  - `dataFields`: *(No description provided)*

### Properties
- **Id**  
  *(No summary provided)*

- **Name**  
  *(No summary provided)*

- **SignerRoles**  
  The roles required to sign the documents.

- **DocumentRoles**  
  *(No summary provided)*

- **Subjects**  
  The type of subjects/parties the document is in regards to.  
  Example: A company and an employee, a school and a student, etc.

- **MergeFields**  
  A list of fields which are merged into the document. The list of fields is required when creating a document order.

- **DataFields**  
  The data fields which will be returned once the document order is completed.

---

## Class: DocumentOrderRequest
### Summary
*(No summary provided)*

### Constructors
#### DocumentOrderRequest(System.Guid, System.Collections.Generic.IList{Zntry.PublicApi.Dto.Subject}, System.Collections.Generic.IList{Zntry.PublicApi.Dto.ContactRef}, System.Collections.Generic.IList{Zntry.PublicApi.Dto.KeyValueField})
*(No summary provided)*
- **Parameters:**
  - `documentOrderDefinitionId`: The definition id for the order.
  - `subjects`: The subjects/parties the document is in regards to.  
    Example: A company and an employee, a school and a student, etc.
  - `contacts`: The contacts which are either signers, recipients, or subjects.
  - `mergeFields`: A list of fields which are merged into the document.

### Properties
- **DocumentOrderDefinitionId**  
  The definition id for the order.

- **BundleRefId**  
  Used for bundling multiple documents to be signed within the same signing flow.

- **Subjects**  
  The subjects/parties the document is in regards to.  
  If only one subject is added, the system will automatically add the customer/school as the other subject.

- **Contacts**  
  The contacts which are either signers, recipients, or subjects.

- **Relationships**  
  Describes the relationship between the contacts.

- **MergeFields**  
  A list of fields which are merged into the document.  
  The fields are defined on the document order definition.

- **DataFields**  
  The data fields which will be returned once the document order is completed.  
  The fields are defined on the document order definition.

---

## Class: File
### Summary
*(No summary provided)*

### Constructors
#### File(System.String, System.String, System.String)
*(No summary provided)*
- **Parameters:**
  - `name`: *(No description provided)*
  - `contentType`: *(No description provided)*
  - `url`: *(No description provided)*

### Properties
- **Name**  
  *(No summary provided)*

- **ContentType**  
  *(No summary provided)*

- **Url**  
  *(No summary provided)*

---

## Class: Document
### Summary
*(No summary provided)*

### Properties
- **Assets**  
  *(No summary provided)*

---

## Class: Group
### Summary
*(No summary provided)*

### Constructors
#### Group(System.String)
*(No summary provided)*
- **Parameters:**
  - `id`: *(No description provided)*

### Properties
- **Id**  
  *(No summary provided)*

- **Name**  
  *(No summary provided)*

- **Update**  
  *(No summary provided)*

### Methods
#### ComputeHash
*(No summary provided)*  
**Returns:** *(No description provided)*

#### IsEqualTo(Zntry.PublicApi.Dto.Group)
*(No summary provided)*
- **Parameters:**
  - `group`: *(No description provided)*  
**Returns:** *(No description provided)*

---

## Interface: IContact
### Summary
Represents a contact.

### Properties
- **Name**  
  *(No summary provided)*

- **NationalId**  
  *(No summary provided)*

- **DateOfBirth**  
  *(No summary provided)*

- **Email**  
  *(No summary provided)*

---

## Class: KeyValueField
### Summary
*(No summary provided)*

### Constructors
#### KeyValueField(System.String, System.String)
*(No summary provided)*
- **Parameters:**
  - `key`: *(No description provided)*
  - `value`: *(No description provided)*

### Properties
- **Key**  
  *(No summary provided)*

- **Value**  
  *(No summary provided)*

---

## Class: Subject
### Summary
A subject represents a party in a contract.  
Example: An employment contract would consist of two subjects: the employee and the company employing the employee.

### Constructors
#### Subject(System.String, System.String)
*(No summary provided)*
- **Parameters:**
  - `type`: *(No description provided)*
  - `id`: *(No description provided)*

### Properties
- **Type**  
  Available types: contact.

- **Id**  
  *(No summary provided)*

- **Data**  
  The data fields required from the type definition.  
  If the subject has been created previously or is part of the contacts on the document order, the data fields can be omitted, and the Id will be used as a reference to the existing subject or contact.

---

## Class: SubjectDefinition
### Summary
A subject represents a party in a contract.  
Example: An employment contract would consist of two subjects: the employee and the company employing the employee.

### Constructors
#### SubjectDefinition(System.String)
*(No summary provided)*
- **Parameters:**
  - `type`: *(No description provided)*

### Properties
- **Type**  
  Available types: contact.

- **DataFields**  
  *(No summary provided)*

- **Required**  
  *(No summary provided)*

- **Optional**  
  *(No summary provided)*
