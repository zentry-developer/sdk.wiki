### The purpose of the SDK is to allow its clients to initiate a signing flow of a document.

A document order specifies **who** should sign the document and **what** they should sign.

The **who** is defined by the properties _Subjects_, _Contacts_, and _Relationships_.

> **_Subjects:_**  
> The subjects/parties the document is in regard to, e.g., a company and an employee, a school and a student, etc.  
> If only one subject is added, the system will automatically add the customer/school as the other subject.

> **_Contacts:_**  
> Signers, recipients, or subjects.

> **_Relationships:_**  
> Defines the relationships between the contacts.

The **what** is defined by the properties _DocumentOrderDefinitionId_, _MergeFields_, and _DataFields_. The **what** is obtained from the `DocumentOrderDefinitionsFacade` which return a list of definitions created by the customer.

> **_DocumentOrderDefinitionId:_**  
> The definition ID for the order. A list of available definitions can be obtained from the `DocumentOrderDefinitionsFacade`.

> **_MergeFields:_**  
> A list of fields that are merged into the document.  
> The fields are defined in the document order definition.

> **_DataFields:_**  
> The data fields that will be returned once the document order is completed.  
> The fields are defined in the document order definition.
