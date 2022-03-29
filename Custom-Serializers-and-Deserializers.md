# Custom Serializers

**Since 0.8.7**

Custom serializers allow adjusting the serialization of specific types in case the default is not suitable.

Custom serializers must implement the `ValueSerializer<T>` interface which has only one method - `serialize`. This method takes two arguments:
- The instance to be serialized
- a `SerializationContext` instance representing the current serialization context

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

Serializer instances are registered on the `JsonLdSerializer` for specific types. JB4JSON-LD will use the same instance, so they should have no state.

# Custom Deserializers

**Since 0.9.0**

Custom deserializers allow adjusting the deserialization of specific types in case the default is not suitable.

Custom deserializers must implement the `ValueDeserializer<T>` interface which has only one method - `deserialize`. This method takes two arguments:
- The JSON-LD node to be deserialized. It is represented as a Map of attributes to values.
- a `DeserializationContext` instance representing the current deserialization context.

The method should return the deserialized value.

Note that since the deserialization first _expands_ the JSON-LD input, the JSON-LD node passed to the custom deserializer will be expanded as well. This in particular means that the values of the map will be always lists (unless they represent the `@id` attribute, which is always singular).

## Example

A simplistic example of a custom deserializer (taken from the tests) may look as follows:

```Java
public class EmployeeDeserializer implements ValueDeserializer<Employee> {
        @Override
        public Employee deserialize(Map<?, ?> jsonNode, DeserializationContext<Employee> ctx) {
            final Employee result = new Employee();
            result.setUri(URI.create(jsonNode.get(JsonLd.ID).toString()));
            final Map<?, ?> firstNameMap = (Map<?, ?>) ((List<?>) jsonNode.get(Vocabulary.FIRST_NAME)).get(0);
            result.setFirstName(firstNameMap.get(JsonLd.VALUE).toString());
            final Map<?, ?> lastNameMap = (Map<?, ?>) ((List<?>) jsonNode.get(Vocabulary.LAST_NAME)).get(0);
            result.setLastName(lastNameMap.get(JsonLd.VALUE).toString());
            return result;
        }
    }
```

Deserializer instances are registered on the `JsonLdDeserializer` for specific types. JB4JSON-LD will use the same instance, so they should have no state.