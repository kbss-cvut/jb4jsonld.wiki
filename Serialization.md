Currently, the library outputs JSON-LD corresponding the the [_compacted_](https://www.w3.org/TR/json-ld11-api/#compaction) format, but without context, .i.e., properties are referenced by their full IRI. Context support is planned in the future.

Data properties are serialized as attribute values, object properties are serialized as embedded objects. If an instance is referenced in multiple places, only the first occurrence is written as a full JSON object, other occurrences are serialized as IRIs of the instance.
