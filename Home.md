# Java JSON Schema Generator

The [victools/jsonschema-generator](https://github.com/victools/jsonschema-generator) repository is home to multiple artifacts that are published independently to ["The Central Repository" (Sonatype)](https://central.sonatype.org/) and from there to others like "Maven Central".
Besides the main generator library itself, there are a few modules providing some standard configurations for your convenience.

_There may be other available modules outside of this repository. Refer to the main [README](https://github.com/victools/jsonschema-generator/blob/master/README.md) for the list of known modules._

This documentation aims at always covering the latest released version of the `jsonschema-generator` and its (standard) modules. There is no documentation for previous versions at this stage.
Please refer to the [CHANGELOG](https://github.com/victools/jsonschema-generator/blob/master/CHANGELOG.md) for a list of the incremental changes.

***

## 1. JSON Schema Generator
The [victools:jsonschema-generator](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-generator) aims at allowing the generation of JSON Schema (Draft 6, Draft 7 or Draft 2019-09) to document Java code.
This is expressly not limited to _JSON_ but also allows for a Java API to be documented (i.e. including methods and the associated return values).

### 1.1 Configuration through Options
The schema generation caters for a certain degree of flexibility out-of-the-box.  
Various aspects can be toggled on/off by including or excluding respective `Option`s.

| # | Standard `Option` | Behavior if included | Behavior if excluded |
| --- | --- | --- | --- |
|  1 | `SCHEMA_VERSION_INDICATOR` | Setting appropriate `$schema` attribute on main schema being generated | No `$schema` attribute is being added |
|  2 | `ADDITIONAL_FIXED_TYPES` | In addition to types listed on the right, the following types are also treated specifically: <ul><li>`BigInteger` as `{ "type": "integer" }` schema</li><li>`BigDecimal`/`Number` as `{ "type": "number" }` schema</li><li>`LocalDate`/`LocalDateTime`/`LocalTime`/`ZonedDateTime`/`OffsetDateTime`/`OffsetTime`/`Instant`/`ZoneId`/`Date`/`Calendar`/`UUID` as `{ "type": "string" }` schema</li></ul> | <ul><li>`String`/`Character`/`char`/`CharSequence` are treated as `{ "type": "string" }` schema</li><li>`Boolean`/`boolean` are treated as `{ "type": "boolean" }` schema</li><li>`Integer`/`int`/`Long`/`long`/`Short`/`short`/`Byte`/`byte` are treated as `{ "type": "integer" }` schema</li><li>`Double`/`double`/`Float`/`float` are treated as `{ "type": "number" }` schema</li></ul> |
|  3 | `EXTRA_OPEN_API_FORMAT_VALUES` | Include extra `"format"` values (e.g. `"int32"`, `"int64"`, `"date"`, `"date-time"`, `"uuid"`) for fixed types (primitive/basic types, plus some of the `ADDITIONAL_FIXED_TYPES` if they are enabled as well) | no automatic `"format"` values are being included |
|  4 | `SIMPLIFIED_ENUMS` | Treating encountered enum types as objects, but including only the `name()` method and listing the names of the enum constants as its `enum` values | - |
|  5 | `FLATTENED_ENUMS` | Treating enountered enum types as `{ "type": "string }` schema with the names of the enum constants being listed as its `enum` values | - |
|  6 | `FLATTENED_ENUMS_FROM_TOSTRING` | Treating enountered enum types as `{ "type": "string }` schema with the `toString()` values of the enum constants being listed as its `enum` values | - |
|  7 | `SIMPLIFIED_OPTIONALS` | Treating encountered `Optional` instances as objects, but including only the `get()`, `orElse()` and `isPresent()` methods | - |
|  8 | `FLATTENED_OPTIONALS` | Replacing encountered `Optional` instances as null-able forms of their generic parameter type | - |
|  9 | `VALUES_FROM_CONSTANT_FIELDS` | Attempt to load the values of `static` `final` fields, serialize them via the `ObjectMapper` and include them as the respective schema's `const` value | No `const` values are populated for `static` `final` fields |
| 10 | `PUBLIC_STATIC_FIELDS` | Include `public` `static` fields in an object's `properties` | No `public` `static` fields are included in an object's `properties` |
| 11 | `PUBLIC_NONSTATIC_FIELDS` | Include `public` non-`static` fields in an object's `properties` | No `public` non-`static` fields are included in an object's `properties` |
| 12 | `NONPUBLIC_STATIC_FIELDS` | Include `protected`/`private`/package-visible `static` fields in an object's `properties` | No `protected`/`private`/package-visible `static` fields are included in an object's `properties` |
| 13 | `NONPUBLIC_NONSTATIC_FIELDS_WITH_GETTERS` | Include `protected`/`private`/package-visible non-`static` fields in an object's `properties` if they have corresponding getter methods | No `protected`/`private`/package-visible non-`static` fields with getter methods are included in an object's `properties` |
| 14 | `NONPUBLIC_NONSTATIC_FIELDS_WITHOUT_GETTERS` | Include `protected`/`private`/package-visible non-`static` fields in an object's `properties` if they don't have corresponding getter methods | No `protected`/`private`/package-visible non-`static` fields without getter methods are included in an object's `properties` |
| 15 | `TRANSIENT_FIELDS` | Include `transient` fields in an object's `properties`, if they would otherwise be included according to the `Option`s above | No `transient` fields are included in an object's `properties` even if they would otherwise be included according to the `Option`s above |
| 16 | `STATIC_METHODS` | Include `public` `static` methods in an object's `properties` | No `static` methods are included in an object's `properties` even if they would be included according to the `Option.VOID_METHODS` below |
| 17 | `VOID_METHODS` | Include `public` `void` methods in an object's `properties` | No `void` methods are included in an object's `properties` even if they would be included according to the `Option.STATIC_METHODS` above |
| 18 | `GETTER_METHODS` | Include `public` methods in an object's `properties` if a corresponding field exists that fulfills the usual naming conventions (`getX()`/`x` or `isValid()`/`valid`) | No methods are included in an object's `properties` for which a field exists that fulfills the usual naming conventions |
| 19 | `NONSTATIC_NONVOID_NONGETTER_METHODS` | Include `public` non-`static` non-`void` methods in an object's `properties` for which no field exists that fulfills the usual getter naming conventions | No non-`static`/non-`void`/non-getter methods are included in an object's `properties` |
| 20 | `NULLABLE_FIELDS_BY_DEFAULT` | The schema `type` for a field allows `null` by default unless some configuration specifically says it is not null-able | The schema `type` for a field does not allow for `null` by default unless some configuration specifically says it is null-able |
| 21 | `NULLABLE_METHOD_RETURN_VALUES_BY_DEFAULT` | The schema `type` for a method's return type allows `null` by default unless some configuration specifically says it is not null-able | The schema `type` for a method's return type does not allow for `null` by default unless some configuration specifically says it is null-able |
| 22 | `FIELDS_DERIVED_FROM_ARGUMENTFREE_METHODS` | Include argument-free methods as fields, e.g. the return type of `getName()` will be included as `name` field | Argument-free methods will be included with the appended parentheses |
| 23 | `MAP_VALUES_AS_ADDITIONAL_PROPERTIES` | Setting the `additionalProperties` attribute in each `Map<K, V>` to a schema representing the declared value type `V` | Omitting the `additionalProperties` attribute in `Map<K, V>` schemas by default (thereby allowing additional properties of any type) unless some configuration specifically says something else |
| 24 | `ENUM_KEYWORD_FOR_SINGLE_VALUES` | Using the `enum` keyword for allowed values, even if there is only one. | In case of a single allowed value, use the `const` keyword instead of `enum`. |
| 25 | `FORBIDDEN_ADDITIONAL_PROPERTIES_BY_DEFAULT` | Setting the `additionalProperties` attribute in all object schemas to `false` by default unless some configuration specifically says something else | Omitting the `additionalProperties` attribute in all object schemas by default (thereby allowing any additional properties) unless some configuration specifically says something else |
| 26 | `DEFINITIONS_FOR_ALL_OBJECTS` | Include an entry in the `$defs`/`definitions` for each encountered object type that is not explicitly declared as "inline" via a custom definition | Only include those entries in the `$defs`/`definitions` for object types that are referenced more than once and which are not explicitly declared as "inline" via a custom definition |
| 27 | `DEFINITION_FOR_MAIN_SCHEMA` | Include an entry in the `$defs`/`definitions` for the main/target type and a corresponding `$ref` on the top level (which is only valid from Draft 2019-09 onward). | Define the main/target type "inline". |
| 28 | `INLINE_ALL_SCHEMAS` | Do not include any `$defs`/`definitions` but rather define all sub-schemas "inline" – however, this results in an exception being thrown if the given type contains any kind of circular reference | Depending on whether `DEFINITIONS_FOR_ALL_OBJECTS` is included or excluded. |
| 29 | `PLAIN_DEFINITION_KEYS` | Ensure that the keys for any `$defs`/`definitions` match the regular expression `^[a-zA-Z0-9\.\-_]+$` (as expected by the OpenAPI specification 3.0) | Ensure that the keys for any `$defs`/`definitions` are URI compatible (as expected by the JSON Schema specification) |
| 30 | `ALLOF_CLEANUP_AT_THE_END` | At the very end of the schema generation reduce `allOf` wrappers where it is possible without overwriting any attributes – this also affects the results from custom definitions | Do not attempt to reduce `allOf` wrappers but preserve them as they were generated regardless of them being necessary or not |

For your convenience, there are three `OptionPreset`s containing a number of these `Option`s – but you can create `OptionPreset`s of your own to provide it in the `SchemaGeneratorConfigBuilder`'s constructor.  
Below, you can find the lists of `Option`s included/excluded in the respective standard `OptionPreset`s:
- "F_D" = `FULL_DOCUMENTATION`
- "J_O" = `JAVA_OBJECT`
- "P_J" = `PLAIN_JSON`

| # | Standard `Option` | F_D | J_O | P_J |
| --- | --- | --- | --- | --- |
|  1 | `SCHEMA_VERSION_INDICATOR` | ⬜️ | ⬜️ | ✅ |
|  2 | `ADDITIONAL_FIXED_TYPES` | ⬜️ | ⬜️ | ✅ |
|  3 | `EXTRA_OPEN_API_FORMAT_VALUES` | ⬜️ | ⬜️ | ⬜️ |
|  4 | `SIMPLIFIED_ENUMS` | ✅ | ✅ | ⬜️ |
|  5 | `FLATTENED_ENUMS` | ⬜️ | ⬜️ | ✅ |
|  6 | `FLATTENED_ENUMS_FROM_TOSTRING` | ⬜️ | ⬜️ | ⬜️ |
|  7 | `SIMPLIFIED_OPTIONALS` | ✅ | ✅ | ⬜️ 
|  8 | `FLATTENED_OPTIONALS` | ⬜️ | ⬜️ | ✅ |
|  9 | `VALUES_FROM_CONSTANT_FIELDS` | ✅ | ✅ | ✅ |
| 10 | `PUBLIC_STATIC_FIELDS` | ✅ | ✅ | ⬜️ |
| 11 | `PUBLIC_NONSTATIC_FIELDS` | ✅ | ✅ | ✅ |
| 12 | `NONPUBLIC_STATIC_FIELDS` | ✅ | ⬜️ | ⬜️ |
| 13 | `NONPUBLIC_NONSTATIC_FIELDS_WITH_GETTERS` | ✅ | ⬜️ | ✅ |
| 14 | `NONPUBLIC_NONSTATIC_FIELDS_WITHOUT_GETTERS` | ✅ | ⬜️ | ✅ |
| 15 | `TRANSIENT_FIELDS` | ✅ | ⬜️ | ⬜️ |
| 16 | `STATIC_METHODS` | ✅ | ✅ | ⬜️ |
| 17 | `VOID_METHODS` | ✅ | ✅ | ⬜️ |
| 18 | `GETTER_METHODS` | ✅ | ✅ | ⬜️ |
| 19 | `NONSTATIC_NONVOID_NONGETTER_METHODS` | ✅ | ✅ | ⬜️ |
| 20 | `NULLABLE_FIELDS_BY_DEFAULT` | ✅ | ⬜️ | ⬜️ |
| 21 | `NULLABLE_METHOD_RETURN_VALUES_BY_DEFAULT` | ✅ | ⬜️ | ⬜️ |
| 22 | `FIELDS_DERIVED_FROM_ARGUMENTFREE_METHODS` | ⬜️ | ⬜️ | ⬜️ |
| 23 | `MAP_VALUES_AS_ADDITIONAL_PROPERTIES` | ⬜️ | ⬜️ | ⬜️ |
| 24 | `ENUM_KEYWORD_FOR_SINGLE_VALUES` | ⬜️ | ⬜️ | ⬜️ |
| 25 | `FORBIDDEN_ADDITIONAL_PROPERTIES_BY_DEFAULT` | ⬜️ | ⬜️ | ⬜️ |
| 26 | `DEFINITIONS_FOR_ALL_OBJECTS` | ⬜️ | ⬜️ | ⬜️ |
| 27 | `DEFINITION_FOR_MAIN_SCHEMA` | ⬜️ | ⬜️ | ⬜️ |
| 28 | `INLINE_ALL_SCHEMAS` | ⬜️ | ⬜️ | ⬜️ |
| 29 | `PLAIN_DEFINITION_KEYS` | ⬜️ | ⬜️ | ⬜️ |
| 30 | `ALLOF_CLEANUP_AT_THE_END` | ✅ | ✅ | ✅ |

Via `SchemaGeneratorConfigBuilder.with(Option...)` and `SchemaGeneratorConfigBuilder.without(Option...)` you can add/remove `Option`s – using the respective `OptionPreset` only as a baseline, thereby reducing the number of `Option`s you need to mention individually.

### 1.2 Configuration through Modules
Similar to an `OptionPreset` being a short-cut to including various `Option`s, the concept of `Module`s is a convenient way of including multiple [individual configurations](#13-individual-configurations) or even [advanced configurations](#14-advanced-configurations) (as per the following sections) at once.

You can easily group your own set of configurations into a `Module` if you wish.
However, the main intention behind `Module`s is that they are an entry-point for separate external dependencies you can "plug-in" as required via `SchemaGeneratorConfigBuilder.with(Module)`, like the few standard `Module`s documented below.

_There may be other available modules outside of this repository. Refer to the main [README](https://github.com/victools/jsonschema-generator/blob/master/README.md) for the list of known modules._

### 1.3 Individual Configurations
In order to control various attributes being set during the schema generation, you can define for each (supported) one of them individually how a respective value should be resolved. Overall, you usually have the same configuration options either for:
- an encountered type in general via `SchemaGeneratorConfigBuilder.forTypesInGeneral()` or
- in the context of a specific field via `SchemaGeneratorConfigBuilder.forFields()` or 
- in the context of a specific method's return value via `SchemaGeneratorConfigBuilder.forMethods()`.

As general rules:
1. Returning `null` in any of those individual configurations means that no special handling applies and the next configuration of the same kind will be consulted.
2. **Order matters!** The configurations will be consulted in the order they are set on the `SchemaGeneratorConfigBuilder`. Configurations from `Option`s always go last.
3. You may want to specifically consider or return `null` for cases where `FieldScope.isFakeContainerItemScope()`/`MethodScope.isFakeContainerItemScope()` returns `true`.
Because each individual configuration added via `.forField()` or `.forMethods()` is being called upon twice if the encountered type is a "container" (i.e. an array or subtype of `Collection`).
> E.g. for the given configuration and target class:
```java
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_2019_09);
configBuilder.forField()
        .withTitleResolver(field -> field.getName() + " = " + (field.isFakeContainerItemScope() ? "(fake) " : "(real) ") + field.getSimpleTypeDescription())
        .withDescriptionResolver(field -> "original type = " + field.getContext().getSimpleTypeDescription(field.getDeclaredType()));
JsonNode mySchema = new SchemaGenerator(configBuilder.build())
        .generateSchema(MyClass.class);
```
```java
class MyClass {
    public List<String> texts;
}
```
> The following schema will be generated:
```json
{
  "type": "object",
  "properties": {
    "texts": {
      "type": "array",
      "title": "texts = (real) List<String>",
      "description": "original type = List<String>",
      "items": {
        "type": "string",
        "title": "texts = (fake) String",
        "description": "original type = List<String>"
      }
    }
  }
}
```

The [jsonschema-generator README](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-generator#supported-json-schema-attributes) contains a list of the supported JSON Schema attributes.  
The following list of individual configuration options on the `SchemaGeneratorConfigBuilder` is to a large extent the inverse of that list.

As per the introduction of this section, you have various individual configurations grouped by their scope:
- for an encountered type in general via `SchemaGeneratorConfigBuilder.forTypesInGeneral()` (T) or
- in the context of a specific field via `SchemaGeneratorConfigBuilder.forFields()` (F) or 
- in the context of a specific method's return value via `SchemaGeneratorConfigBuilder.forMethods()` (M) .

| # | T | F/M | Configuration |
| --- | --- | --- | --- |
|   1 | ✅ | ⬜️ | `withIdResolver()` expecting the `"$id"` attribute's value to be returned based on a given `TypeScope` – the first non-`null` value will be applied |
|   2 | ✅ | ⬜️ | `withAnchorResolver()` expecting the `"$anchor"` attribute's value to be returned based on a given `TypeScope` – the first non-`null` value will be applied |
|   3 | ✅ | ⬜️ | `withPropertySorter()` expecting a `Comparator` for sorting an object's fields and methods in the produced `"properties"` – this replaces any previously given sorting algorithm, i.e. only one `Comparator` can be set – by default, fields are listed before methods with each group in alphabetical order |
|   4 | ✅ | ⬜️ | `withDefinitionNamingStrategy()` expecting a `SchemaDefinitionNamingStrategy` that defines what keys to assign to subschemas in the `"definitions"`/`"$defs"` and how to adjust them in case of multiple types having the same name and for a subschema's nullable alternative |
|   4 | ⬜️ | ✅ | `withIgnoreCheck()` expecting the indication to be returned whether a given `FieldScope`/`MethodScope` should be excluded from the generated schema – if any check returns `true`, the field/method will be ignored |
|   5 | ⬜️ | ✅ | `withRequiredCheck()` expecting the indication to be returned whether a given `FieldScope`/`MethodScope` should be included in the `"required"` attribute – if any check returns `true`, the field/method will be deemed `"required"` |
|   6 | ⬜️ | ✅ | `withNullableCheck()` expecting the indication to be returned whether a given `FieldScope`/`MethodScope` may return `null` and should therefore include `"null"` in the generated schema's `"type"` <ul><li>If there is no check or all of them return `null`, the default will be applied (depending on whether `Option.NULLABLE_FIELDS_BY_DEFAULT`/`Option.NULLABLE_METHOD_RETURN_VALUES_BY_DEFAULT` were selected)</li><li>If any check returns `true`, the field/method will be deemed nullable</li><li>Otherwise, the field/method will be deemed not-nullable</li></ul> |
|   7 | ⬜️ | ✅ | `withPropertyNameOverrideResolver()` expecting an alternative name to be returned for a given `FieldScope`/`MethodScope` to be used as key in the containing object's `"properties"` – the first non-`null` value will be applied |
|   8 | ✅ | ✅ | `withTitleResolver()` expecting the `"title"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|   9 | ✅ | ✅ | `withDescriptionResolver()` expecting the `"description"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  10 | ✅ | ✅ | `withDefaultResolver()` expecting the `"default"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied, which will be serialised through the `ObjectMapper` instance provided in the `SchemaGeneratorConfigBuilder`'s constructor |
|  11 | ✅ | ✅ | `withEnumResolver()` expecting the `"const"`/`"enum"` attribute's value(s) to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied, which will be serialised through the `ObjectMapper` instance provided in the `SchemaGeneratorConfigBuilder`'s constructor |
|  12 | ✅ | ✅ | `withAdditionalPropertiesResolver()` expecting the `"additionalProperties"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied;<ul><li>If `Object.class` is being returned, the `"additionalProperties"` attribute will be omitted</li><li>if `Void.class` is being returned, the `"additionalProperties"` will be set to `false`</li><li>If any other type is being returned (e.g. other `Class` or a `ResolvedType`) a corresponding schema will be included in `"additionalProperties"`</li></ul> |
|  13 | ✅ | ✅ | `withPatternPropertiesResolver()` expecting a `Map` of regular expressions to their corresponding allowed types to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied; the regular expression will be included as keys in the `"patternProperties"` attribute with a schema representing the mapped type as the corresponding values |
|  14 | ✅ | ✅ | `withStringMinLengthResolver()` expecting the `"minLength"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  15 | ✅ | ✅ | `withStringMaxLengthResolver()` expecting the `"maxLength"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  16 | ✅ | ✅ | `withStringFormatResolver()` expecting the `"format"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  17 | ✅ | ✅ | `withStringPatternResolver()` expecting the `"pattern"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  18 | ✅ | ✅ | `withNumberInclusiveMinimumResolver()` expecting the `"minimum"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  19 | ✅ | ✅ | `withNumberExclusiveMinimumResolver()` expecting the `"exclusiveMinimum"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  20 | ✅ | ✅ | `withNumberInclusiveMaximumResolver()` expecting the `"maximum"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  21 | ✅ | ✅ | `withNumberExclusiveMaximumResolver()` expecting the `"exclusiveMaximum"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  22 | ✅ | ✅ | `withNumberMultipleOfResolver()` expecting the `"multipleOf"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  23 | ✅ | ✅ | `withArrayMinItemsResolver()` expecting the `"minItems"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  24 | ✅ | ✅ | `withArrayMaxItemsResolver()` expecting the `"maxItems"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |
|  25 | ✅ | ✅ | `withArrayUniqueItemsResolver()` expecting the `"uniqueItems"` attribute's value to be returned based on a given `TypeScope`/`FieldScope`/`MethodScope` – the first non-`null` value will be applied |

### 1.4 Advanced Configurations
When all of the above configuration options are insufficient to achieve your requirements, there are some more advanced configurations you can resort to.

#### 1.4.1 Instance Attribute Overrides
If you want to set an attribute that is missing in the supported [Individual Configurations](#13-individual-configurations) for fields/methods or just want to have the last say in what combination of attribute values is being set for a field/method, you can use the following configurations:
- `SchemaGeneratorConfigBuilder.forFields().withInstanceAttributeOverride()`
- `SchemaGeneratorConfigBuilder.forMethods().withInstanceAttributeOverride()`

All defined overrides will be applied in the order of having been added to the `SchemaGeneratorConfigBuilder`. Each receiving the then-current set of attributes on an `ObjectNode` which can be freely manipulated.

#### 1.4.2 Type Attribute Overrides
Similarly to (but not quite the same as) the [Instance Attribute Overrides](141-instance-attribute-overrides) for fields/methods you can add missing attributes or manipulate collected ones on a per-type level through the following configuration:
- `SchemaGeneratorConfigBuilder.forTypesInGeneral().withTypeAttributeOverride()`

All defined overrides will be applied in the order of having been added to the `SchemaGeneratorConfigBuilder`.
Each receiving the then-current type definition including the collected set of attributes on an `ObjectNode` which can be freely manipulated.

#### 1.4.3 Target Type Overrides
Java does not support multiple type alternatives to be declared. This means you may have to declare a rather generic type on a field or as a method's return value even though there is only a finite list of types that you actually expect to be returned.
To improve the generated schema by listing the actual alternatives via `"anyOf"`, you can make use of the following configurations:
- `SchemaGeneratorConfigBuilder.forFields().withTargetTypeOverridesResolver()`
- `SchemaGeneratorConfigBuilder.forMethods().withTargetTypeOverridesResolver()`

E.g. for the `value` field in the following class you may know that the returned value is either a `String` or a `Number` but there is no common supertype but `Object` that can be declared:
```java
class ExampleForTargetTypeOverrides {
    private Object value;

    public void setValue(String textValue) {
        this.value = textValue;
    }
    public void setValue(Number numericValue) {
        this.value = numericValue;
    }
}
```
This could be solved by the following configuration:
```java
configBuilder.forFields().withTargetTypeOverridesResolver(field -> {
        if (field.getDeclaringType().getErasedType() == ExampleForTargetTypeOverrides.class
                && field.getName().equals("value")) {
            return Stream.of(String.class, Number.class)
                    .map(specificSubtype -> field.getContext().resolve(specificSubtype))
                    .collect(Collectors.toList());
        }
        return null;
    });
```
The generated schema would like this then:
```json
{
    "type": "object",
    "properties": {
        "value": {
            "anyOf": [
                { "type": "string" },
                { "type": "number" }
            ]
        }
    }
}
```

#### 1.4.4 Subtype Resolver
When a declared type is not too broad as in the example for [Target Type Overrides](143-target-type-overrides) above, but rather an appropriate supertype or interface. You may also want to list the alternative implementations via `"anyOf"` wherever you encounter an `abstract` class or interface.
In order to reflect Java's polymorphism, you can make use of the following configuration:
- `SchemaGeneratorConfigBuilder.forTypesInGeneral().withSubtypeResolver()`

E.g. to replace every occurrence of the `Animal` interface with the `Cat` and `Dog` implementations:
```java
configBuilder.forTypesInGeneral().withSubtypeResolver((declaredType, generationContext) -> {
        if (declaredType.getErasedType() == Animal.class) {
            TypeContext typeContext = generationContext.getTypeContext();
            return Arrays.asList(
                    typeContext.resolveSubtype(declaredType, Cat.class),
                    typeContext.resolveSubtype(declaredType, Dog.class)
            );
        }
        return null;
    });
```
This can of course be more generalised by employing your reflections library of choice for scanning your classpath for all implementations of an encountered type.  
Probably a good idea for another `Module`. 😉

#### 1.4.5 Custom Type Definitions
When all the generic configurations are not enough to achieve your specific requirements, you can still directly define parts of the schema yourself through the following configuration:
- `SchemaGeneratorConfigBuilder.forTypesInGeneral().withCustomDefinitionProvider()`

Useful methods available in the context of a custom definition provider are:
- `SchemaGenerationContext.getGeneratorConfig().getObjectMapper().readTree()` allowing you to parse a string into a json (schema), in case you prefer to statically provide (parts of) the custom definitions
- `SchemaGenerationContext.createStandardDefinition()` for creating an inline definition of the given scope, allowing you to apply changes on top (similar to attribute overrides); thereby avoiding the need to manually create everything from scratch
- `SchemaGenerationContext.createStandardDefinitionReference()` for creating a temporarily empty node which will be populated later with either a `$ref` or the appropriate inline schema, i.e. in order to not produce an inline definition – thereby allowing you to avoid endless loops in case of circular references.
- `SchemaGenerationContext.getTypeContext().resolve()` allowing you to produce `ResolvedType` instances which are expected by various other methods

On the `CustomDefinition`'s constructor, you are able to decide whether it should be "inlined"  and whether or not the attributes collected through the various other [Individual Configurations](#13-individual-configurations) shall be added or not.

#### 1.4.6 Custom Property Definitions
When not even the [Custom Type Definitions](#145-custom-type-definitions) are flexible enough for you and you need to consider the specific field/method context in which a type is being encountered, there is one last path you can take:
- `SchemaGeneratorConfigBuilder.forFields().withCustomDefinitionProvider()`
- `SchemaGeneratorConfigBuilder.forMethods().withCustomDefinitionProvider()`

Apart from the given `FieldScope`/`MethodScope` input parameter, these are pretty much the same as the [Custom Type Definitions](#145-custom-type-definitions) described above.

By their very nature, a field/method schema is always going to be defined "in-line" since it cannot be re-used. However, you can still decide whether or not the attributes collected through the various other [Individual Configurations](#13-individual-configurations) shall be added or not, through the `AttributeInclusion` parameter in the `CustomPropertyDefinition`'s constructor.

## 2. Jackson Module
### 2.1 Features
The [victools:jsonschema-module-jackson](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-jackson) provides a number of standard configurations for deriving JSON Schema attributes from `jackson` annotations as well as looking up appropriate (annotated) subtypes.

1. Set a field/method's "description" as per `@JsonPropertyDescription`
2. Set a type's "description" as per `@JsonClassDescription`.
3. Override a field's property name as per `@JsonProperty` annotations.
4. Ignore fields that are marked with a `@JsonBackReference` annotation.
5. Ignore fields that are deemed to be ignored according to various other `jackson-annotations` (e.g. `@JsonIgnore`, `@JsonIgnoreType`, `@JsonIgnoreProperties`) or are otherwise supposed to be excluded.
6. Treat enum types as plain strings as per the `@JsonValue` annotated method, if there is one and the `JacksonOption.FLATTENED_ENUMS_FROM_JSONVALUE` was provided (i.e. this is an "opt-in").
7. Optionally: treat enum types as plain strings, as per each enum constant's `@JsonProperty` annotation, if all values of an enum have such annotations and the `JacksonOption.FLATTENED_ENUMS_FROM_JSONPROPERTY` was provided (i.e. this is an "opt-in").
8. Optionally: sort an object's properties according to its `@JsonPropertyOrder` annotation, if the `JacksonOption.RESPECT_JSONPROPERTY_ORDER` was provided (i.e. this is an "opt-in").
9. Subtype resolution according to `@JsonSubTypes` on a supertype in general or directly on specific fields/methods as an override of the per-type behavior unless `JacksonOption.SKIP_SUBTYPE_LOOKUP` was provided (i.e. this is an "opt-out").
10. Apply structural changes for subtypes according to `@JsonTypeInfo` on a supertype in general or directly on specific fields/methods as an override of the per-type behavior unless `JacksonOption.IGNORE_TYPE_INFO_TRANSFORM` was provided (i.e. this is an "opt-out").
    - Considering `@JsonTypeInfo.include` with values `As.PROPERTY`, `As.EXISTING_PROPERTY`, `As.WRAPPER_ARRAY`, `As.WRAPPER_OBJECT`
    - Considering `@JsonTypeInfo.use` with values `Id.CLASS`, `Id.NAME`

Schema attributes derived from annotations on getter methods are also applied to their associated fields.

### 2.2 Usage
Passing into `SchemaGeneratorConfigBuilder.with(Module)`, optionally providing `JacksonOption` values in the module's constructor.

```java
import com.github.victools.jsonschema.generator.SchemaGeneratorConfigBuilder;
import com.github.victools.jsonschema.generator.SchemaVersion;
import com.github.victools.jsonschema.module.jackson.JacksonModule;
import com.github.victools.jsonschema.module.jackson.JacksonOption;
```
```java
JacksonModule module = new JacksonModule(
        JacksonOption.FLATTENED_ENUMS_FROM_JSONVALUE
);
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_2019_09)
    .with(module);
```

## 3. Javax Validation Module
### 3.1 Features
The [victools:jsonschema-module-javax-validation](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-javax-validation) provides a number of standard configurations for deriving JSON Schema attributes from `javax.validation` annotations.

1. Determine whether a member is not nullable, base assumption being that all fields and method return values are nullable if not annotated. Based on `@NotNull`/`@Null`/`@NotEmpty`/`@NotBlank`.
2. Populate list of "required" fields/methods for objects if `JavaxValidationOption.NOT_NULLABLE_FIELD_IS_REQUIRED`/`JavaxValidationOption.NOT_NULLABLE_METHOD_IS_REQUIRED` is being provided respectively (i.e. this is an "opt-in").
3. Populate "minItems" and "maxItems" for containers (i.e. arrays and collections). Based on `@Size`/`@NotEmpty`.
4. Populate "minLength" and "maxLength" for strings. Based on `@Size`/`@NotEmpty`/`@NotBlank`.
5. Populate "format" for strings. Based on `@Email`, can be "email" or "idn-email" depending on whether `JavaxValidationOption.PREFER_IDN_EMAIL_FORMAT` is being provided.
6. Populate "pattern" for strings. Based on `@Pattern`/`@Email`, if `JavaxValidationOption.INCLUDE_PATTERN_EXPRESSIONS` is being provided (i.e. this is an "opt-in").
7. Populate "minimum"/"exclusiveMinimum" for numbers. Based on `@Min`/`@DecimalMin`/`@Positive`/`@PositiveOrZero`.
8. Populate "maximum"/"exclusiveMaximum" for numbers. Based on `@Max`/`@DecimalMax`/`@Negative`/`@NegativeOrZero`.

Schema attributes derived from validation annotations on fields are also applied to their respective getter methods.  
Schema attributes derived from validation annotations on getter methods are also applied to their associated fields.

### 3.2 Validation Groups
The `javax.validation` annotations cater for a `groups` parameter to be added to allow different sets of validations to be applied under different circumstances.
Via `.forValidationGroups()` you're able to indicate which `groups` should be considered during the schema generation. Without specifying particular groups via `.forValidationGroups()`, no filtering will be applied – i.e. all supported `javax.validation` annotations will be considered regardless of their respective `groups`.

### 3.3 Usage
Passing into `SchemaGeneratorConfigBuilder.with(Module)`, optionally providing `JavaxValidationOption` values in the module's constructor and/or specifying validation groups to filter by via `.forValidationGroups()`.

```java
import com.github.victools.jsonschema.generator.SchemaGeneratorConfigBuilder;
import com.github.victools.jsonschema.generator.SchemaVersion;
import com.github.victools.jsonschema.module.javax.validation.JavaxValidationModule;
import com.github.victools.jsonschema.module.javax.validation.JavaxValidationOption;
```
```java
JavaxValidationModule module = new JavaxValidationModule(JavaxValidationOption.PREFER_IDN_EMAIL_FORMAT)
    .forValidationGroups(YourGroupFlag.class);
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_2019_09)
    .with(module);
```

## 4. Swagger 1.5 Module
### 4.1 Features
The [victools:jsonschema-module-swagger-1.5](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-swagger-1.5) provides a number of standard configurations for deriving JSON Schema attributes from `swagger` (1.5.x) annotations.

1. Set a field/method's "description" as per `@ApiModelProperty(value = ...)`
2. Set a type's "title" as per `@ApiModel(value = ...)` unless `SwaggerOption.NO_APIMODEL_TITLE` was provided (i.e. this is an "opt-out")
3. Set a type's "description" as per `@ApiModel(description = ...)` unless `SwaggerOption.NO_APIMODEL_DESCRIPTION` was provided (i.e. this is an "opt-out")
4. Ignore a field/method if `@ApiModelProperty(hidden = true)` and `SwaggerOption.IGNORING_HIDDEN_PROPERTIES` was provided (i.e. this is an "opt-in")
5. Override a field's property name as per `@ApiModelProperty(name = ...)` if `SwaggerOption.ENABLE_PROPERTY_NAME_OVERRIDES` was provided (i.e. this is an "opt-in")
6. Indicate a number's (field/method) "minimum" (inclusive) according to `@ApiModelProperty(allowableValues = "range[...")`
7. Indicate a number's (field/method) "exclusiveMinimum" according to `@ApiModelProperty(allowableValues = "range(...")`
8. Indicate a number's (field/method) "maximum" (inclusive) according to `@ApiModelProperty(allowableValues = "range...]")`
9. Indicate a number's (field/method) "exclusiveMaximum" according to `@ApiModelProperty(allowableValues = "range...)")`
10. Indicate a field/method's "const"/"enum" as per `@ApiModelProperty(allowableValues = ...)` if it is not a numeric range declaration

Schema attributes derived from `@ApiModelProperty` on fields are also applied to their respective getter methods.  
Schema attributes derived from `@ApiModelProperty` on getter methods are also applied to their associated fields.

### 4.2 Usage
Passing into `SchemaGeneratorConfigBuilder.with(Module)`, optionally providing `SwaggerOption` values in the module's constructor.

```java
import com.github.victools.jsonschema.generator.SchemaGeneratorConfigBuilder;
import com.github.victools.jsonschema.generator.SchemaVersion;
import com.github.victools.jsonschema.module.swagger15.SwaggerModule;
import com.github.victools.jsonschema.module.swagger15.SwaggerOption;
```
```java
SwaggerModule module = new SwaggerModule(
        SwaggerOption.ENABLE_PROPERTY_NAME_OVERRIDES,
        SwaggerOption.IGNORING_HIDDEN_PROPERTIES
);
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_2019_09)
    .with(module);
```
## 5. Swagger 2 Module
### 5.1 Features
The [victools:jsonschema-module-swagger-2](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-swagger-2) provides a number of standard configurations for deriving JSON Schema attributes from OpenAPI/`swagger` (2.x) `@Schema` annotations.

 1. From `@Schema(description = …)` on types in general, derive `"description"`.
 2. From `@Schema(title = …)` on types in general, derive `"title"`.
 3. From `@Schema(subTypes = …)` on types in general, derive `"anyOf"` alternatives.
 4. From `@Schema(anyOf = …)` on types in general (as alternative to `subTypes`), derive `"anyOf"` alternatives.
 5. From `@Schema(name = …)` on types in general, derive the keys/names in `"definitions"`/`"$defs"`.
 6. From `@Schema(description = …)` on fields/methods, derive `"description"`.
 7. From `@Schema(title = …)` on fields/methods, derive `"title"`.
 8. From `@Schema(implementation = …)` on fields/methods, override represented type.
 9. From `@Schema(hidden = true)` on fields/methods, skip certain properties.
10. From `@Schema(name = …)` on fields/methods, override property names.
11. From `@Schema(ref = …)` on fields/methods, replace subschema with `"$ref"` to external/separate schema.
12. From `@Schema(allOf = …)` on fields/methods, include `"allOf"` parts.
13. From `@Schema(not = …)` on fields/methods, include the indicated `"not"` subschema.
14. From `@Schema(required = true)` on fields/methods, mark property as `"required"` in the schema containing the property.
15. From `@Schema(requiredProperties = …)` on fields/methods, derive its `"required"` properties.
16. From `@Schema(minProperties = …)` on fields/methods, derive its `"minProperties"`.
17. From `@Schema(maxProperties = …)` on fields/methods, derive its `"maxProperties"`.
18. From `@Schema(nullable = true)` on fields/methods, include `null` in its `"type"`.
19. From `@Schema(allowableValues = …)` on fields/methods, derive its `"const"`/`"enum"`.
20. From `@Schema(defaultValue = …)` on fields/methods, derive its `"default"`.
21. From `@Schema(minLength = …)` on fields/methods, derive its `"minLength"`.
22. From `@Schema(maxLength = …)` on fields/methods, derive its `"maxLength"`.
23. From `@Schema(format = …)` on fields/methods, derive its `"format"`.
24. From `@Schema(pattern = …)` on fields/methods, derive its `"pattern"`.
25. From `@Schema(multipleOf = …)` on fields/methods, derive its `"multipleOf"`.
26. From `@Schema(minimum = …, exclusiveMinimum = …)` on fields/methods, derive its `"minimum"`/`"exclusiveMinimum"`.
27. From `@Schema(maximum = …, exclusiveMaximum = …)` on fields/methods, derive its `"maximum"`/`"exclusiveMaximum"`.
28. From `@ArraySchema(minItems = …)` on fields/methods, derive its `"minItems"`.
29. From `@ArraySchema(maxItems = …)` on fields/methods, derive its `"maxItems"`.
30. From `@ArraySchema(uniqueItems = …)` on fields/methods, derive its `"uniqueItems"`.

Schema attributes derived from `@Schema`/`@ArraySchema` on fields are also applied to their respective getter methods.
Schema attributes derived from `@Schema`/`@ArraySchema` on getter methods are also applied to their associated fields.

### 5.2 Usage
Passing into `SchemaGeneratorConfigBuilder.with(Module)`.

```java
import com.github.victools.jsonschema.generator.SchemaGeneratorConfigBuilder;
import com.github.victools.jsonschema.generator.SchemaVersion;
import com.github.victools.jsonschema.module.swagger2.Swagger2Module;
```
```java
Swagger2Module module = new Swagger2Module();
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_2019_09)
    .with(module);
```

## 6. Maven Plugin
The [victools:jsonschema-maven-plugin](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-maven-plugin) allows you to incorporate the generation of JSON Schemas from your code into your build process.
There are a number of basic configuration options as well as the possibility to define any kind of configurations through a `Module` of your own.

### 6.1 Target Types to generate Schemas for
The designated types can be mentioned separately (with dots as package separator) or in the form of glob patterns (with `/` as package separator) in `<classNames>` and/or included as part of their packages through `<packageNames>`. Through `<excludeClassNames>` you can further narrow down the type selection.

```xml
<plugin>
    <groupId>com.github.victools</groupId>
    <artifactId>jsonschema-maven-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>generate</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <classNames>com/myOrg/myApp/My*</classNames>
        <packageNames>com/myOrg/myApp/package?</packageNames>
        <excludeClassNames>com/myOrg/myApp/**Hidden*</excludeClassNames>
    </configuration>
</plugin>
```

### 6.2 Basic Configuration Options
There are some additional parameters available in the plugin `<configuration>`:

| # | Tag | Default | Description |
| --- | --- | --- | --- |
|  1 | `<schemaFilePath>` | `src/main/resources` | Directory to generate all schemas in |
|  2 | `<schemaFileName>` | `{0}-schema.json` | Relative path from the `<schemaFilePath>` including the file name pattern. Two placeholders are supported: `{0}` will be replaced with the respective simple class name (e.g. `TypeA`) `{1}` will be replaced with the respective package path (e.g. `com/myOrg/myApp`) in case you want to preserve the original package structure |
|  3 | `<schemaVersion>` | `DRAFT_7` | JSON Schema version to apply (`DRAFT_6`, `DRAFT_7` or `DRAFT_2019_09`) |

The standard generator [`Option`s](#11-configuration-through-options) can be included via the `<options>` tag:
```xml
<options>
    <preset>FULL_DOCUMENTATION</preset>
    <enabled>
        <option>DEFINITIONS_FOR_ALL_OBJECTS</option>
        <option>FORBIDDEN_ADDITIONAL_PROPERTIES_BY_DEFAULT</option>
    </enabled>
    <disabled>SCHEMA_VERSION_INDICATOR</disabled>
</options>
```

### 6.3 Further configurations through Modules
Through the `<modules>` tag you can include the standard modules – potentially with their `<options>` if there are any:
```xml
<modules>
    <module>
        <name>Jackson</name>
        <options>
            <option>FLATTENED_ENUMS_FROM_JSONVALUE</option>
        </options>
    </module>
</modules>
```
You can also group any kind of configurations into a Module of your own and include it via its full class name, e.g.
```xml
<modules>
    <module>
        <className>com.myOrg.myApp.CustomModule</className>
    </module>
</modules>
```

## 7. FAQ
### 7.1 Is there a Gradle Plugin?
There currently is no Gradle Plugin as such, but you could use the [JavaExec Gradle Plugin](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.JavaExec.html) – as per this [StackOverflow answer](https://stackoverflow.com/a/61046794/5127499).

### 7.2 What about enums?
Enums are a special construct for which there are multiple options:
1. `Option.FLATTENED_ENUMS` (which is part of the `OptionPreset.PLAIN_JSON`)
   - This defines an enum as `{ "type": "string", "enum": ["VALUE1", "VALUE2"] }` with the `name()` method being called on each possible enum value.
   - If there is only one enum value, it will be set as `"const"` instead.
   - Such an enum representation will always be in-lined and not moved into the `"definitions"`.
2. `Option.SIMPLIFIED_ENUMS`(which is part of the `OptionPreset.JAVA_OBJECT` and `OptionPreset.FULL_DOCUMENTATION`)
   - This treats enums like any other class but hiding some methods and listing the possible enum values as `"enum"`/`"const"` on the `name()` method.
3. Using neither of the two `Option`s above will let them be handled like any other class (unless there are further configurations taking care of enums).
4. The `JacksonModule` comes with two more alternatives:
   - `JacksonOption.FLATTENED_ENUMS_FROM_JSONVALUE`, behaving like `Option.FLATTENED_ENUMS` but looking-up the respective values via the `@JsonValue` annotated method.
   - `JacksonOption.FLATTENED_ENUMS_FROM_JSONPROPERTY`, behaving like `Option.FLATTENED_ENUMS` but looking-up the respective values via the `@JsonProperty` annotation on each enum value/constant.
5. Write your own custom definition provider or re-use the `EnumModule` class, e.g. like this:
```java
ObjectMapper objectMapper = new ObjectMapper();
// make use of your enum handling e.g. through your own serializer
// objectMapper.registerModule(new YourCustomEnumSerializerModule());
configBuilder.with(new EnumModule(possibleEnumValue -> {
    try {
        String valueInQuotes = objectMapper.writeValueAsString(possibleEnumValue);
        return valueInQuotes.substring(1, valueInQuotes.length() - 1);
    } catch (JsonProcessingException ex) {
        throw new IllegalStateException(ex);
    }
}));
```

### 7.3 Where can I find some more configuration examples?
Internally, a number of the standard `Option`s are realized via [Individual Configurations](#13-individual-configurations) and/or [Advanced Configurations](#14-advanced-configurations) – grouped into `Module`s.   
These make for excellent [examples](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-generator/src/main/java/com/github/victools/jsonschema/generator/impl/module) to get you started into your own setup, if the existing `Option`s do not cover your specific requirements.

### 7.4 How to represent a `Map<K, V>` in a generated schema?
By default, a `Map` will be treated like any other type – i.e. most likely a simple `{ "type": "object" }` without many further details if you use the `OptionPreset.PLAIN_JSON` or otherwise ignore methods.
The following are the two most common approaches:
 1. Indicate the value type `V` as the expected type for any `"additionalProperties"` by including the `Option.MAP_VALUES_AS_ADDITIONAL_PROPERTIES`.   
You may also want to consider including the `Option.FORBIDDEN_ADDITIONAL_PROPERTIES_BY_DEFAULT` to forbid `"additionalProperties"` everywhere else.
 2. If you have a clear idea of how the key type `K` will be serialized, you could also describe valid keys via `"patternProperties"` instead – like this:
```java
configBuilder.forTypesInGeneral()
    .withPatternPropertiesResolver((scope) -> {
        if (scope.getType().isInstanceOf(Map.class)) {
            // within a Map<Key, Value> allow additional properties of the Value type, with purely alphabetic keys
            Map<String, Type> patternProperties = new HashMap<>();
            // theoretically, you could derive an appropriate schema from the key type, accessible via the same getTypeParameterFor() method
            // if no type parameters are defined, this will result in `{}` to be set as value schema and thereby allowing any values for matching keys
            patternProperties.put("^[a-zA-Z]+$", scope.getTypeParameterFor(Map.class, 1));
            return patternProperties;
        }
        return null;
    });
```
Refer to https://json-schema.org/understanding-json-schema/reference/regular_expressions.html for a description of how to build valid patterns.

### 7.5 How to populate `default` values?
The short answer is: via the `withDefaultResolver()` – one of the [Individual Configurations](#13-individual-configurations).   
The exact details depend on how the `default` value can be determined.
1. If the `default` value is explicitly stated via some kind of annotation, it might be as simple as this:
```java
configBuilder.forFields().withDefaultResolver(field -> {
    JsonProperty annotation = field.getAnnotationConsideringFieldAndGetter(JsonProperty.class);
    return annotation == null || annotation.defaultValue().isEmpty() ? null : annotation.defaultValue());
});
```
2. If the `default` value is only set in code, and you cannot or don't want to maintain that piece of information twice this can get a bit more advanced. Here assuming your own classes all have a default no-args constructor and conventional getters:
```java
ConcurrentMap<Class<?>, Object> instanceCache = new ConcurrentHashMap<>();
configBuilder.forFields().withDefaultResolver(field -> {
    Class<?> declaringClass = field.getDeclaringType().getErasedType();
    if (!field.isFakeContainerItemScope()
            && declaringClass.getName().startsWith("your.package")) {
        MethodScope getter = field.findGetter();
        if (getter != null) {
            try {
                Object instance = instanceCache.computeIfAbsent(declaringClass, declaringClass::newInstance);
                Object defaultValue = getter.getRawMember().invoke(instance);
                return defaultValue;
            } catch (Exception ex) {
                // most likely missing a no-args constructor
            }
        }
    }
    return null;
});
```

## 8. Motivation
This started out as (and still is) a personal project. After writing Java code professionally for over a decade, I am more and more consumed with rather theoretical work in my role as a business analyst and product owner – i.e. writing specifications instead of code. However, my past still causes me to research available libraries and components when coming up with ideas for new features, based on which I can then (at least try to) write "realistic" specifications, i.e. features that can be feasibly implemented without requiring our developers to create something from scratch (who'd want to spend their valuable time and resources for that?). Open Source is awesome! Unfortunately, such research does not always yield satisfying results.

The background for this particular requirement was very close to my heart as it affected me personally quite often. I'm working at Torque IT Solutions – a small company that puts a lot of emphasis on providing software products instead of building custom applications for each customer. That means, such a product needs to be generic enough to be a fit for every customer. Amongst other things, we do this through heaps of configuration options. In order to achieve the desired flexibility, these configurations are sometimes very technical. E.g. allowing our customers (i.e. users) to define JavaScript expressions based on our own Java DOM. In reality this means quite often: customers can configure it themselves but will still ask us/me to provide those expression. However, that poses the challenge of documenting our DOM in a way that it can be used without having access to the code itself or its JavaDoc.
I couldn't find a nice way of doing the above without sentencing myself to constantly maintain a huge amount of documentation.

It was development time again! I only needed to find some existing standard for documenting data structures (there would surely be a way of automatically generating it from code then) and somehow visualize it, to allow non-developers to use it. I quickly decided on the JSON Schema specification (although still in Draft version 6 then) and started working on my [react-jsonschema-inspector](https://github.com/CarstenWickner/react-jsonschema-inspector) component. While I had already spent considerable amounts of my spare time on this frontend component (my first ReactJS component – I really missed the strong Java typing!), I realized that the existing JSON Schema generation libraries typically expected some specific annotations throughout the code base for the sole purpose of generating a JSON Schema. I surely wasn't expecting our developers to go through hundreds of classes and specifying schema parts (by this time Draft version 7) throughout the codebase. And none of the existing generation library seemed to allow for methods to be documented (understandable, if you only aim at documenting a JSON structure, but not good enough for my purposes after all).

Once more: development time! A new JSON Schema generation library needed to be created, as Open Source of course! At least I was back in my familiar Java world. The whole topic of introspecting java types was a fun challenge that ended in me adopting the use of the awesome `com.fasterxml/classmate` library – written by one of the maintainers of the Jackson library, i.e. one who had worked with this kind of thing for a number of years already.
Then it was only about abstracting the actual schema generation from its configuration while still allowing almost all aspects of the process to be customized to not force someone else to create yet another generation library just because mine was too opinionated to be reusable (especially since Draft 2019-09 had just been published).

In our existing codebase, we already had annotations for various purposes: Jackson annotations to facilitate the (de)serialization for our Rest API, Swagger annotations to document that Rest API, javax.validation annotations for realizing automatic validations of incoming data and during persistence. I very much liked the modular configuration approach in Jackson so I ended up employing the same principle to wrap a few standard configurations for easier re-use. Feedback from some early adopters led to those few standard configurations to be further extended – especially the subtype resolution/polymorphism seemed to have been an important point also in the creation of other libraries, e.g. for the [mbknor-jackson-jsonSchema](https://github.com/mbknor/mbknor-jackson-jsonSchema).