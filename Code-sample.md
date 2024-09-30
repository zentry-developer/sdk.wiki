` var definitions = await _definitionsFacade.ListDocumentOrderDefinitions();
 var definition = definitions.First(d => d.Name == "Skolekontrakt");

 var childId = RandomId();
 var parent1Id = RandomId();
 var parent2Id = RandomId();
 
 var group = new Group(RandomId())
 {
     Name = RandomName()
 };

 var contacts = new List<ContactRef>
 {
     new Contact(childId, RandomName())
     {
         NationalId = RandomNationalId(),
         SignerRoles = new List<string> { "subject" },
         Group = group
     },
     new Contact(parent1Id, RandomName())
     {
         Email = $"{parent1Id}@zentry.dk",
         SignerRoles = new List<string> { "guardian" },
         Group = group
     },
     new Contact(parent2Id, RandomName())
     {
         Email = $"{parent2Id}@zentry.dk",
         SignerRoles = new List<string> { "guardian" },
         Group = group
     }
 };

 var relations = new List<ContactRelation>
 {
     new ContactRelation(parent1Id, childId, new List<string> { "legal-guardian" }),
     new ContactRelation(parent2Id, childId, new List<string> { "legal-guardian" })
 };

 var subjects = new List<Subject> { new("contact", childId) };

 var mergeFields = new List<KeyValueField>
 {
     new KeyValueField("elevnavn", "Jens Jensen"),
     new KeyValueField("elevefternavn", "Jensen"),
     new KeyValueField("elevadresse", "Paradisæblevej 8, 8000 Aarhus"),
     new KeyValueField("elevnummer", "8888"),
     new KeyValueField("klassetrin", "9")
 };


 await _ordersFacade.CreateDocumentOrders(new List<DocumentOrderRequest>
 {
     new(definition.Id, subjects, contacts, mergeFields)
     {
         Relationships = relations
     }
 })`