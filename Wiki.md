# Java JSON Schema Generator

The [victools/jsonschema-generator](https://github.com/victools/jsonschema-generator) repository is home to multiple artifacts that are published independently to ["The Central Repository" (Sonatype)](https://central.sonatype.org/) and from there to others like "Maven Central".
Besides the main generator library itself, there are a few modules providing some standard configurations for your convenience.

_There may be other available modules outside of this repository. Refer to the main [README](https://github.com/victools/jsonschema-generator/blob/master/README.md) for the list of known modules._

**Table of Contents**
- [1. JSON Schema Generator](#1-json-schema-generator)
- [2. Jackson Module](#2-jackson-module)
- [3. Javax Validation Module](#3-javax-validation-module)
- [4. Swagger 1.5 Module](#4-swagger-15-module)
- [5. Motivation](#5-motivation)

## 1. JSON Schema Generator
The [victools:jsonschema-generator](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-generator) aims at allowing the generation of JSON Schema (Draft 7 or Draft 2019-09) to document Java code.
This is expressly not limited to _JSON_ but also allows for a Java API to be documented (i.e. including methods and the associated return values).

### 1.1 Configuration
_to come_

## 2. Jackson Module
The [victools:jsonschema-module-jackson](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-jackson) provides a number of standard configurations for deriving JSON Schema attributes from `jackson` annotations (e.g. "description", property name overrides, what properties to ignore) as well as looking up appropriate (annotated) subtypes.

### 2.1 Configuration
_to come_

## 3. Javax Validation Module
The [victools:jsonschema-module-javax-validation](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-javax-validation) provides a number of standard configurations for deriving JSON Schema attributes from `javax.validation` annotations (e.g. which properties are nullable or not, their "minimum"/"maximum", "minItems"/"maxItems", "minLength"/"maxLength").

### 3.1 Configuration
_to come_

## 4. Swagger 1.5 Module
The [victools:jsonschema-module-swagger-1.5](https://github.com/victools/jsonschema-generator/tree/master/jsonschema-module-swagger-1.5) provides a number of standard configurations for deriving JSON Schema attributes from `swagger` (1.5.x) annotations (e.g. "description", property name overrides, what properties to ignore, their "minimum"/"maximum", "const"/"enum").

### 4.1 Configuration
_to come_

## 5. Motivation
This started out as (and still is) a personal project. After writing Java code professionally for over a decade, I am more and more consumed with rather theoretical work in my role as a business analyst and product owner – i.e. writing specifications instead of code. However, my past still causes me to research available libraries and components when coming up with ideas for new features, based on which I can then (at least try to) write "realistic" specifications, i.e. features that can be feasibly implemented without requiring our developers to create something from scratch (who'd want to spend their valuable time and resources for that). Open Source is awesome! Unfortunately, such research does not always yield satisfying results.

The background for this particular requirement was very close to my heart as it affected me personally quite often. I'm working at Torque IT Solutions – a small company that puts a lot of emphasis on providing software products instead of building custom applications for each customer. That means, such a product needs to be generic enough to be a fit for every customer. Amongst other things, we do this through heaps of configuration options. In order to achieve the desired flexibility, these configurations are sometimes very technical. E.g. allowing our customers (i.e. users) to define JavaScript expressions based on our own Java DOM. That poses the challenge of documenting our DOM in a way that it can be used without having access to the code itself or its JavaDoc.
I couldn't find a nice way of doing the above without sentencing myself to constantly maintain a huge amount of documentation.

It was development time again! I only needed to find some existing standard for documenting data structures (there would surely be a way of automatically generating it from code then) and somehow visualize it, to allow non-developers to use it. I quickly decided on the JSON Schema specification (although still in Draft version 6 then) and started working on my [react-jsonschema-inspector](https://github.com/CarstenWickner/react-jsonschema-inspector) component. While I had already spent considerable amounts of my spare time on this frontend component (my first ReactJS component – I really missed the strong Java typing!), I realized that the existing JSON Schema generation libraries typically expected some specific annotations throughout the code base for the sole purpose of generating a JSON Schema. I surely wasn't expecting our developers to go through hundreds of classes and specifying schema parts (by this time Draft version 7) throughout the codebase. And none of them seemed to allow for methods to be documented (understandable, if you only aim at documenting a JSON structure).

Once more: development time! A new JSON Schema generation library needed to be created, as Open Source of course! At least I was back in my familiar Java world. The whole topic of introspecting java types was a fun challenge that ended in me adopting the use of the awesome `com.fasterxml/classmate` library – written by one of the maintainers of the Jackson library, i.e. one who had worked with this kind of thing for a number of years already.
Then it was only about abstracting the actual schema generation from its configuration while still allowing almost all aspects of the process to be customized to not force someone else to create yet another generation library just because mine was too opinionated to be reusable (especially since Draft 2019-09 had just been published).

In our existing codebase, we already had annotations for various purposes: Jackson annotations to facilitate the (de)serialization for our Rest API, Swagger annotations to document that Rest API, javax.validation annotations for realizing automatic validations of incoming data. I very much liked the modular configuration approach in Jackson so I ended up employing the same principle to wrap a few standard configurations for easier re-use. Feedback from some early adopters lead to those few standard configurations to be further extended – especially the subtype resolution/polymorphism seemed to have been an important point also in the creation of other libraries, e.g. for the [mbknor-jackson-jsonSchema](https://github.com/mbknor/mbknor-jackson-jsonSchema).