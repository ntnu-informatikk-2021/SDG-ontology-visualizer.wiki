## Ontology related endpoints

The root for these endpoints is located in `backend/src/routes/ontologies.ts`

- `/ontologies/relations/{classId}`
    - Input type: `string`
    - Returns `Array<Ontology>`
- `/ontologies/subclasses/{classId}`
    - Input type: `string`
    - Returns `Array<OntologyEntity>`
- `/ontologies/annotations/{classId}`
    - Input type: `string`
    - Returns `OntologyEntity`

- `/ontologies/description/{classId}`
  - Input type: `string`
  - Returns `string`
