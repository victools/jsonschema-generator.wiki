# Java JSON Schema Generator

The [victools/jsonschema-generator](https://github.com/victools/jsonschema-generator) repository is home to multiple artifacts that are published independently to ["The Central Repository" (Sonatype)](https://central.sonatype.org/) and from there to others like "Maven Central".
Besides the main generator library itself, there are a few modules providing some standard configurations for your convenience.

_There may be other available modules outside of this repository. Refer to the main [README](https://github.com/victools/jsonschema-generator/blob/master/README.md) for the list of known modules._

***

**Table of Contents**

[1. JSON Schema Generator](#1-json-schema-generator)  
[1.1 Configuration through Options](#11-configuration-through-options)  
[1.2 Configuration through Modules](#12-configuration-through-modules)  
[1.3 Individual Configurations](#13-individual-configurations)  
[1.4 Advanced Configurations](#14-advanced-configurations)

[2. Jackson Module](#2-jackson-module)  
[2.1 Features](#21-features)  
[2.2 Usage](#22-usage)

[3. Javax Validation Module](#3-javax-validation-module)  
[3.1 Features](#31-features)  
[3.2 Validation Groups](#32-validation-groups)  
[3.3 Usage](#33-usage)

[4. Swagger 1.5 Module](#4-swagger-15-module)  
[4.1 Features](#41-features)  
[4.2 Usage](#42-usage)

[5. Motivation](#5-motivation)  

***

## 1. JSON Schema Generator
The [victools:jsonschema-generator](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-generator) aims at allowing the generation of JSON Schema (Draft 7 or Draft 2019-09) to document Java code.
This is expressly not limited to _JSON_ but also allows for a Java API to be documented (i.e. including methods and the associated return values).

### 1.1 Configuration through Options
_to come: `OptionPreset`s and standard `Option`s_

### 1.2 Configuration through Modules
_to come: what are modules for and reference to examples_

### 1.3 Individual Configurations
_to come: individual attribute resolvers_

### 1.4 Advanced Configurations
_to come: Custom Definitions and Attribute Overrides_

## 2. Jackson Module
### 2.1 Features
The [victools:jsonschema-module-jackson](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-jackson) provides a number of standard configurations for deriving JSON Schema attributes from `jackson` annotations as well as looking up appropriate (annotated) subtypes.

1. Set a field/method's "description" as per `@JsonPropertyDescription`
2. Set a type's "description" as per `@JsonClassDescription`.
3. Override a field's property name as per `@JsonProperty` annotations.
4. Ignore fields that are marked with a `@JsonBackReference` annotation.
5. Ignore fields that are deemed to be ignored according to various other `jackson-annotations` (e.g. `@JsonIgnore`, `@JsonIgnoreType`, `@JsonIgnoreProperties`) or are otherwise supposed to be excluded.
6. Treat enum types as plain strings as per the `@JsonValue` annotated method, if there is one and the `JacksonOption.FLATTENED_ENUMS_FROM_JSONVALUE` was provided (i.e. this is an "opt-in").
7. Subtype resolution according to `@JsonSubTypes` on a supertype in general or directly on specific fields/methods as an override of the per-type behavior unless `JacksonOption.SKIP_SUBTYPE_LOOKUP` was provided (i.e. this is an "opt-out").
8. Apply structural changes for subtypes according to `@JsonTypeInfo` on a supertype in general or directly on specific fields/methods as an override of the per-type behavior unless `JacksonOption.IGNORE_TYPE_INFO_TRANSFORM` was provided (i.e. this is an "opt-out").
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
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_7)
    .with(module);
```

## 3. Javax Validation Module
### 3.1 Features
The [victools:jsonschema-module-javax-validation](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-javax-validation) provides a number of standard configurations for deriving JSON Schema attributes from `javax.validation` annotations.

_more details to come_

### 3.2 Validation Groups
_more details to come_

### 3.3 Usage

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
SchemaGeneratorConfigBuilder configBuilder = new SchemaGeneratorConfigBuilder(SchemaVersion.DRAFT_7)
    .with(module);
```

## 5. Motivation
This started out as (and still is) a personal project. After writing Java code professionally for over a decade, I am more and more consumed with rather theoretical work in my role as a business analyst and product owner – i.e. writing specifications instead of code. However, my past still causes me to research available libraries and components when coming up with ideas for new features, based on which I can then (at least try to) write "realistic" specifications, i.e. features that can be feasibly implemented without requiring our developers to create something from scratch (who'd want to spend their valuable time and resources for that). Open Source is awesome! Unfortunately, such research does not always yield satisfying results.

The background for this particular requirement was very close to my heart as it affected me personally quite often. I'm working at Torque IT Solutions – a small company that puts a lot of emphasis on providing software products instead of building custom applications for each customer. That means, such a product needs to be generic enough to be a fit for every customer. Amongst other things, we do this through heaps of configuration options. In order to achieve the desired flexibility, these configurations are sometimes very technical. E.g. allowing our customers (i.e. users) to define JavaScript expressions based on our own Java DOM. That poses the challenge of documenting our DOM in a way that it can be used without having access to the code itself or its JavaDoc.
I couldn't find a nice way of doing the above without sentencing myself to constantly maintain a huge amount of documentation.

It was development time again! I only needed to find some existing standard for documenting data structures (there would surely be a way of automatically generating it from code then) and somehow visualize it, to allow non-developers to use it. I quickly decided on the JSON Schema specification (although still in Draft version 6 then) and started working on my [react-jsonschema-inspector](https://github.com/CarstenWickner/react-jsonschema-inspector) component. While I had already spent considerable amounts of my spare time on this frontend component (my first ReactJS component – I really missed the strong Java typing!), I realized that the existing JSON Schema generation libraries typically expected some specific annotations throughout the code base for the sole purpose of generating a JSON Schema. I surely wasn't expecting our developers to go through hundreds of classes and specifying schema parts (by this time Draft version 7) throughout the codebase. And none of them seemed to allow for methods to be documented (understandable, if you only aim at documenting a JSON structure).

Once more: development time! A new JSON Schema generation library needed to be created, as Open Source of course! At least I was back in my familiar Java world. The whole topic of introspecting java types was a fun challenge that ended in me adopting the use of the awesome `com.fasterxml/classmate` library – written by one of the maintainers of the Jackson library, i.e. one who had worked with this kind of thing for a number of years already.
Then it was only about abstracting the actual schema generation from its configuration while still allowing almost all aspects of the process to be customized to not force someone else to create yet another generation library just because mine was too opinionated to be reusable (especially since Draft 2019-09 had just been published).

In our existing codebase, we already had annotations for various purposes: Jackson annotations to facilitate the (de)serialization for our Rest API, Swagger annotations to document that Rest API, javax.validation annotations for realizing automatic validations of incoming data. I very much liked the modular configuration approach in Jackson so I ended up employing the same principle to wrap a few standard configurations for easier re-use. Feedback from some early adopters lead to those few standard configurations to be further extended – especially the subtype resolution/polymorphism seemed to have been an important point also in the creation of other libraries, e.g. for the [mbknor-jackson-jsonSchema](https://github.com/mbknor/mbknor-jackson-jsonSchema).