# Custom Serializers

**Since 0.8.7**

Custom serializers allow adjusting the serialization of specific types in case the default is not suitable.

Custom serializers must implement the `ValueSerializer<T>` interface which has only one method - `serialize`. This method takes two arguments:
- The instance to be serialized
- a `SerializationContext` instance representing the current serialization context (DUH)

and returns a `JSONNode` representing the serialized value. The serialization context contains some important contextual data, like the field being serialized (if available) and the IRI of the property that this attribute represents (again, if available). Note that, for example, if the value being serialized is an element of a collection, the field and the attribute IRI may not be available.

## Example

Here's a simplistic example that demonstrates how custom serializer for `LocalDate` can be implemented to serialize instances as ISO-formatted string node.

```Java
public class LocalDateSerializer implements ValueSerializer<LocalDate> {
    @Override
    public JsonNode serialize(LocalDate value, SerializationContext<LocalDate> ctx) {
        return JsonNodeFactory.createLiteralNode(ctx.getAttributeId(), value.toString());
    }
}
```

Of course, such a simple serializer could have been declared as a lambda.

Serializers are registered on the `JsonLdSerializer` instance for specific types. JB4JSON-LD will then create the serializer instance when necessary and invoke it. This also means that the serializer must have a public no-arg constructor and _should not_ have any state.

# Custom Deserializers

TBD