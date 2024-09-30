## Class: Zntry.PublicApi.Dto.ContactRef

#### Zntry.PublicApi.Dto.ContactRef.#ctor(System.String)
- **Parameters:**
  - `id`: 

- **Zntry.PublicApi.Dto.ContactRef.Id**  

- **Zntry.PublicApi.Dto.ContactRef.SignerRoles**  
### Summary
If the contact should sign the document, the required role from the definition should be added.
            student (contact must sign as a student, if under aged the legal guardians will sign on the students behalf)


- **Zntry.PublicApi.Dto.ContactRef.DocumentRoles**  
### Summary
recipient (contact will receive the document(, only applies )


## Class: Zntry.PublicApi.Dto.Contact

#### Zntry.PublicApi.Dto.Contact.#ctor(System.String,System.String)
- **Parameters:**
  - `id`: 
  - `name`: 

- **Zntry.PublicApi.Dto.Contact.Group**  

- **Zntry.PublicApi.Dto.Contact.Update**  

- **Zntry.PublicApi.Dto.Contact.NationalId**  

- **Zntry.PublicApi.Dto.Contact.DateOfBirth**  

- **Zntry.PublicApi.Dto.Contact.Email**  

- **Zntry.PublicApi.Dto.Contact.Name**  

#### Zntry.PublicApi.Dto.Contact.ComputeHash

#### Zntry.PublicApi.Dto.Contact.IsEqualTo(Zntry.PublicApi.Dto.Contact)
- **Parameters:**
  - `contact`: 

## Class: Zntry.PublicApi.Dto.ContactRelation

#### Zntry.PublicApi.Dto.ContactRelation.#ctor(System.String,System.String,System.Collections.Generic.IList{System.String})
- **Parameters:**
  - `contactId`: 
  - `isRelatedToContactId`: 
  - `asType`: 

- **Zntry.PublicApi.Dto.ContactRelation.ContactId**  
### Summary
The contact for which the relationship is seen from.


- **Zntry.PublicApi.Dto.ContactRelation.IsRelatedToContactId**  
### Summary
The contact which the "ContactId" is related to.


- **Zntry.PublicApi.Dto.ContactRelation.AsType**  
### Summary
The type/types which describes the relationship.
            Available types: legal-guardian


## Class: Zntry.PublicApi.Dto.DocumentOrder

- **Zntry.PublicApi.Dto.DocumentOrder.Id**  

- **Zntry.PublicApi.Dto.DocumentOrder.Created**  

- **Zntry.PublicApi.Dto.DocumentOrder.Document**  
### Summary
Will be null until the status is Completed


- **Zntry.PublicApi.Dto.DocumentOrder.Data**  
### Summary
Will be null until the status is Completed


- **Zntry.PublicApi.Dto.DocumentOrder.Status**  
### Summary
Pending = 1, Declined = 2, Completed = 3


- **Zntry.PublicApi.Dto.DocumentOrder.DocumentOrderDefinitionId**  
### Summary
The original document order definition


## Class: Zntry.PublicApi.Dto.DocumentOrderDefinition

#### Zntry.PublicApi.Dto.DocumentOrderDefinition.#ctor(System.Guid,System.String,System.Collections.Generic.IList{System.String},System.Collections.Generic.IList{System.String},System.Collections.Generic.IList{Zntry.PublicApi.Dto.SubjectDefinition},System.Collections.Generic.IList{System.String},System.Collections.Generic.IList{Zntry.PublicApi.Dto.DataFieldDefinition})
- **Parameters:**
  - `id`: 
  - `name`: 
  - `signerRoles`: 
  - `documentRoles`: 
  - `subjects`: 
  - `mergeFields`: 
  - `dataFields`: 

- **Zntry.PublicApi.Dto.DocumentOrderDefinition.Id**  

- **Zntry.PublicApi.Dto.DocumentOrderDefinition.Name**  

- **Zntry.PublicApi.Dto.DocumentOrderDefinition.SignerRoles**  
### Summary
The roles required to sign the documents


- **Zntry.PublicApi.Dto.DocumentOrderDefinition.DocumentRoles**  

- **Zntry.PublicApi.Dto.DocumentOrderDefinition.Subjects**  
### Summary
The type of subjects/parties the document is in regards to. Ex a company and a employee. A school and a student
                etv.


- **Zntry.PublicApi.Dto.DocumentOrderDefinition.MergeFields**  
### Summary
I a list of fields which is merged into the document. The list of fields are required when creating a document
                order.


- **Zntry.PublicApi.Dto.DocumentOrderDefinition.DataFields**  
### Summary
The data fields which will be returned once the document order is completed.


## Class: Zntry.PublicApi.Dto.DocumentOrderRequest

#### Zntry.PublicApi.Dto.DocumentOrderRequest.#ctor(System.Guid,System.Collections.Generic.IList{Zntry.PublicApi.Dto.Subject},System.Collections.Generic.IList{Zntry.PublicApi.Dto.ContactRef},System.Collections.Generic.IList{Zntry.PublicApi.Dto.KeyValueField})
- **Parameters:**
  - `documentOrderDefinitionId`: The definition id for the order
  - `subjects`: The subjects/parties the document is in regards to. Ex a company and a employee. A school and a student etv.
  - `contacts`: The contacts which is either signers, recipients or subjects
  - `mergeFields`: A list of fields which is merged into the document.

- **Zntry.PublicApi.Dto.DocumentOrderRequest.DocumentOrderDefinitionId**  
### Summary
The definition id for the order


- **Zntry.PublicApi.Dto.DocumentOrderRequest.BundleRefId**  
### Summary
Used for bundling multiple documents to be signed within the same signing flow.


- **Zntry.PublicApi.Dto.DocumentOrderRequest.Subjects**  
### Summary
The subjects/parties the document is in regards to. Ex a company and a employee. A school and a student etc.
            If only one subject is added the system will automatically add the customer/school as the other subject


- **Zntry.PublicApi.Dto.DocumentOrderRequest.Contacts**  
### Summary
The contacts which is either signers, recipients or subjects


- **Zntry.PublicApi.Dto.DocumentOrderRequest.Relationships**  
### Summary
Describes the relationship between the contacts


- **Zntry.PublicApi.Dto.DocumentOrderRequest.MergeFields**  
### Summary
A list of fields which is merged into the document.
            The fields are defined on the document order definition.


- **Zntry.PublicApi.Dto.DocumentOrderRequest.DataFields**  
### Summary
The data fields which will be returned once the document order is completed
            The fields are defined on the document order definition.


## Class: Zntry.PublicApi.Dto.File

#### Zntry.PublicApi.Dto.File.#ctor(System.String,System.String,System.String)
- **Parameters:**
  - `name`: 
  - `contentType`: 
  - `url`: 

- **Zntry.PublicApi.Dto.File.Name**  

- **Zntry.PublicApi.Dto.File.ContentType**  

- **Zntry.PublicApi.Dto.File.Url**  

## Class: Zntry.PublicApi.Dto.Document

- **Zntry.PublicApi.Dto.Document.Assets**  

#### Zntry.PublicApi.Dto.Document.#ctor(System.String,System.String,System.String)
- **Parameters:**
  - `name`: 
  - `contentType`: 
  - `url`: 

## Class: Zntry.PublicApi.Dto.Group

#### Zntry.PublicApi.Dto.Group.#ctor(System.String)
- **Parameters:**
  - `id`: 

- **Zntry.PublicApi.Dto.Group.Id**  

- **Zntry.PublicApi.Dto.Group.Name**  

- **Zntry.PublicApi.Dto.Group.Update**  

#### Zntry.PublicApi.Dto.Group.ComputeHash

#### Zntry.PublicApi.Dto.Group.IsEqualTo(Zntry.PublicApi.Dto.Group)
- **Parameters:**
  - `group`: 

## Class: Zntry.PublicApi.Dto.Interfaces.IContact

- **Zntry.PublicApi.Dto.Interfaces.IContact.Name**  

- **Zntry.PublicApi.Dto.Interfaces.IContact.NationalId**  

- **Zntry.PublicApi.Dto.Interfaces.IContact.DateOfBirth**  

- **Zntry.PublicApi.Dto.Interfaces.IContact.Email**  

## Class: Zntry.PublicApi.Dto.KeyValueField

#### Zntry.PublicApi.Dto.KeyValueField.#ctor(System.String,System.String)
- **Parameters:**
  - `key`: 
  - `value`: 

- **Zntry.PublicApi.Dto.KeyValueField.Key**  

- **Zntry.PublicApi.Dto.KeyValueField.Value**  

## Class: Zntry.PublicApi.Dto.Subject

#### Zntry.PublicApi.Dto.Subject.#ctor(System.String,System.String)
- **Parameters:**
  - `type`: 
  - `id`: 

- **Zntry.PublicApi.Dto.Subject.Type**  
### Summary
Available types: contact


- **Zntry.PublicApi.Dto.Subject.Id**  

- **Zntry.PublicApi.Dto.Subject.Data**  
### Summary
The data fields required from the type definition.
                If the subject has been created previously or is part of the contacts on the document order the data fields can be
                omitted and the Id will be used as a reference to the existing subject or contact.


## Class: Zntry.PublicApi.Dto.SubjectDefinition

#### Zntry.PublicApi.Dto.SubjectDefinition.#ctor(System.String,System.Object)
- **Parameters:**
  - `type`: 
  - `data`: 

- **Zntry.PublicApi.Dto.SubjectDefinition.Type**  
### Summary
Available types: contact


- **Zntry.PublicApi.Dto.SubjectDefinition.Data**  
### Summary
The data fields required from the type definition.
            If the subject has been created previously or is part of the contacts in the document order the data field can be omitted.


