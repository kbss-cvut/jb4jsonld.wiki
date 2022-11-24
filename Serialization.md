Currently, the library outputs JSON-LD corresponding the the [_compacted_](https://www.w3.org/TR/json-ld11-api/#compaction) format. Since version **0.10.0**, it is possible to select whether the output will contain `@context` or whether the serializer will use full IRIs as attributes of the JSON object. The two corresponding classes are:
- `cz.cvut.kbss.jsonld.serialization.CompactedJsonLdSerializer`
- `cz.cvut.kbss.jsonld.serialization.ContextBuildingJsonLdSerializer`

Data properties are serialized as attribute values, object properties are serialized as embedded objects. If an instance is referenced in multiple places, only the first occurrence is written as a full JSON object, other occurrences are serialized as IRIs of the instance.
