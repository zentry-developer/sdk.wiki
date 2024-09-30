
The purpose of the SDK is to allow it's clients to initiate a signing flow of a document.

A signing flow is initiated by creating an document order which is defined by an document order definition.

A document order specifies **who** should sign the document and **what** they should sign.

The **who** is defined by the properties _Subjects_, _Contacts _and _Relationsships_.

> _Subjects:_
> The subjects/parties the document is in regards to. Ex a company and a employee. A school and a student etc.
> If only one subject is added the system will automatically add the customer/school as the other subject

> _Contacts:_
> The contacts which is either signers, recipients or subjects

> _Relationsships:_
> Describes the relationship between the contacts



The **what** is defined by the properties _documentOrderDefinitionId_, _mergeFields_ and _dataFields_.









