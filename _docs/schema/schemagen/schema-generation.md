---
layout: page
title: Generating JSON Schema from .Net Types
bookmark: Basics
permalink: /schema/schemagen/:title/
icon: fas fa-tag
order: "01.06.1"
---
_JsonSchema.Net.Generation_ is an extension package to _JsonSchema.Net_ that provides JSON Schema generation from .Net types.

## Source generation {#schema-schemagen-source-generation}

If you're building for Native AOT or just want your schemas generated at compile time, use the source generator:

```c#
[GenerateJsonSchema]
public class MyType
{
    [Required]
    public string Name { get; set; }
    
    [Minimum(0)]
    public int Value { get; set; }
}
```

This creates a static property you can use directly:

```c#
var schema = GeneratedJsonSchemas.MyType;
```

> The source generator doesn't use runtime reflection, so it works everywhere, including Native AOT.
{: .prompt-tip}

More details on the [Source Generation](./automatic-generation) page.

## Runtime generation {#schema-schemagen-runtime}

You can also generate schemas using `.FromType<T>()`:

```c#
var schema = new JsonSchemaBuilder().FromType<MyType>().Build();
```

A non-generic overload, `FromType(Type, ...)`, is also available for cases where the type is not known at compile time.

This method uses reflection and won't work with Native AOT.

## IMPORTANT {#schema-schemagen-disclaimer}

Ideally, this functionality should be used to create a starting point in authoring a schema.  The schemas output by this library should be reviewed by actual people prior to being put into a production system.  This can be accomplished via approval tests or some other change review mechanism.

> The JSON Schema team generally recommends against real-time schema generation.
{: .prompt-danger }

The suggested approach is to have a dedicated schema generation data model, separate from your domain model and DTOs, from which schemas are generated.  Generation can be done as an independent developer activity or as part of a CI/CD build chain.  This helps separate serialization and validation concerns and prevent overburdening your domain/DTO models with a bunch of attributes.

## Making better schemas {#schema-schemagen-best-practices}

The above will give you a basic schema that will include the `type` keyword, and maybe a listing of the properties.  But many times you have more detailed requirements of the data you're receiving.  For example,

- some properties may be required
- string properties may have length requirements
- numeric properties may have value range requirements

All of these and more are supplied via a set of attributes that can be applied to properties, and some can be applied to to types.  The following attributes are included in this package:

- Numeric values
  - `Minimum`
  - `ExclusiveMinimum`
  - `Maximum`
  - `ExclusiveMaximum`
  - `MultipleOf`
- Strings
  - `MinLength`
  - `MaxLength`
  - `Pattern`
- Arrays
  - `MinItems`
  - `MaxItems`
  - `UniqueItems`
  - `AdditionalItems`
- Objects
  - `AdditionalProperties`
- All
  - `Id`
  - `Required` & `Nullable` (see below)
  - `Obsolete`\* (translates to `deprecated`)
  - `JsonExclude`\*\*
  - `Title`
  - `Description`
  - `Const` \*\*\*
  - `Default` \*\*\*
  - `ReadOnly`
  - `WriteOnly`
- Conditional (see [Conditionals](./conditional-generation))
  - `If`
  - `IfEnum`
  - `IfMin`
  - `IfMax`

\* The `[Obsolete]` attribute is `System.Obsolete`.  All of the others have been defined within this library.  `System.ComponentModel.DataAnnotations` support is available via the separate [Data Annotations](./data-annotations) package.

\*\* The `[JsonExclude]` attribute functions equivalently to `[JsonIgnore]` (see below).  It is included to allow generation to skip a property or an enum member while allowing serialization to consider it.

 \*\*\* Even though the `const` and `default` keywords in JSON Schema can accept any JSON value, because they are attributes, `[Const]` and `[Default]` can only accept values which are compile-time constants.

> `System.ComponentModel.DataAnnotations` attributes are not handled by this library directly.  Support is provided via the separate [Data Annotations](./data-annotations) package.
{: .prompt-info }

Simply add the attributes directly to the properties and the corresponding keywords will be added to the schema.

For properties typed with generic collections, like `List<T>`, the schema will automatically generate an `items` keyword and generate a schema for the indicated `T`.  To specify that attributes should be applied to a generic parameter, use the `GenericParameter` property, and identify which parameter is to be attributed use a zero-based numeric index.

For example, this object:

```c#
class MyClass
{
    [UniqueItems(true)]
    [Minimum(10, GenericParameter = 0)]
    public List<int> MyList{ get; set; }
}
```

will be translated to this schema:

```json
{
  "type": "object",
  "properties": {
    "MyList": {
      "type": "array",
      "items": {
        "type": "integer",
        "minimum": 10
      },
      "uniqueItems": true
    }
  }
}
```

The generator also supports these .Net-defined attributes:

- `JsonPropertyName` - supports custom property naming (more on naming below)
- `JsonNumberHandling`\* - supports allowing numeric values in strings or only as numbers as well as allowing the `NaN`, `Infinity`, and `-Infinity` values.
- `JsonIgnore`\* - ignores a property or an enum member

\* These attributes were introduced with .Net 5.  The .Net Standard 2.0 version of the library also provides a definition for them.

The generator will handle most common types:

- numeric types (`int`, `decimal`, etc.)
- `bool`
- `string`
- enumerations (mapped to strings; [source generation](./automatic-generation#source-generation-enums) can instead describe them as integers, or either, to match their serialization)
- `Uri`
- `JsonPointer` (from [JsonPointer.Net](https://www.nuget.org/packages/JsonPointer.Net/))
- `JsonObject`, `JsonArray`, & `JsonValue` (from namespace `System.Text.Json.Nodes`)
- `Guid`
- `DateTime`
- collections (`IEnumerable<T>`)
- string-keyed dictionaries (`Dictionary<string, TValue>`)
- enumeration-keyed dictionaries (keys are mapped to strings)
- POCOs

For POCOs, read-only properties and fields will be marked with a `readOnly` keyword, and write-only properties (those with only a setter) will be marked with a `writeOnly` keyword.  These behaviors can be overridden by applying the appropriate keyword with a `false` value.

Lastly, property names will either be listed as declared in code (default) or sorted by name.  This is controlled via the `SchemaGeneratorConfiguration.PropertyOrder` property.

### Fractional attribute values and .Net 11 {#schema-schemagen-net11-rounding}

Because `decimal` is not a valid attribute parameter type, `[Minimum]`, `[Maximum]`, `[ExclusiveMinimum]`, `[ExclusiveMaximum]`, and `[MultipleOf]` accept their value as a `double` and convert it to `decimal` for the schema.

.Net 11 [changed how `double` is converted to `decimal`](https://learn.microsoft.com/en-us/dotnet/core/compatibility/11).  .Net 10 and earlier round the `double` to 15 significant digits during the conversion, which hides the fact that most fractional values cannot be represented exactly in binary.  .Net 11 converts the exact binary value instead.  For runtime (reflection-based) generation, this changes the keyword values that these attributes produce.

```c#
public class Foo
{
    [Minimum(4.789)]
    public decimal Bar { get; set; }
}
```

|Runtime|Generated keyword|
|:-|:-|
|.Net 10 and earlier|`"minimum": 4.789`|
|.Net 11|`"minimum": 4.7889999999999997015720509808`|

Integers and fractions that have an exact binary representation (e.g. `0.5`, `0.25`, `0.125`) are not affected.

> This change comes from the runtime, not from this library.  It occurs when the application runs on .Net 11, regardless of which version of _JsonSchema.Net.Generation_ is installed.
{: .prompt-warning }

To keep the previous values, each of these attributes has an optional `useNet10CompatibleRounding` constructor parameter, added in _JsonSchema.Net.Generation_ v7.5.0.

- `false` (default) uses the conversion provided by the runtime, so the generated value depends on the .Net version.
- `true` applies the .Net 10 rounding (15 significant digits) when running on .Net 11.  It has no effect on .Net 10 and earlier, which already round this way.

```c#
public class Foo
{
    [Minimum(4.789)]        // runtime decides: 4.7889999999999997015720509808 on .Net 11
    public decimal Bar { get; set; }

    [Minimum(4.789, true)]  // always 4.789
    public decimal Baz { get; set; }

    [Maximum(10.1, useNet10CompatibleRounding: true, GenericParameter = 0)]  // always 10.1
    public List<decimal> Values { get; set; }
}
```

The conditional attributes `[IfMin]` and `[IfMax]` provide the same option as a [`UseNet10CompatibleRounding` property](./conditional-generation#if-min-max).

> [Source generation](./automatic-generation) is not affected.  It reads the value as it is written in the code, so `[Minimum(4.789)]` produces `4.789` on all frameworks, and `useNet10CompatibleRounding` is not needed.
{: .prompt-info }

### Setting identifiers and referencing external schemas

In JSON Schema, the `$id` keyword is the primary way to create an identifier for a schema.  To create an identifier for a .Net type, you'll use the `[Id]` attribute along with a URI.  This has two effects:

- If the attribute is found on the root type (the type used in the `.FromType<T>()` call), then the `$id` keyword will be added to the schema.
- If the attribute is found on a type used for a property, then a reference (`$ref`) will be created.

For example, let's look at these classes:

```c#
[Id("https://docs.json-everything.net/foo")]
class Foo
{
    public Bar Value { get; set; }
}

[Id("https://docs.json-everything.net/bar")]
class Bar
{
    public int Number { get; set; }
}
```

When we call `.FromType<Foo>()`, the following schema will be generated:

```json
{
  "$id": "https://docs.json-everything.net/foo",
  "type": "object",
  "properties": {
    "Value": { "$ref": "https://docs.json-everything.net/bar" }
  }
}
```

Notice that the attribute on `Foo` was converted to an `$id` keyword, but the attribute on `Bar` was used in a reference.

Another way to apply references is through the configuration's `ExternalReferences` property.  This property is a mapping that allows you to provide an `$id` URI for a given type, and can be useful for when you don't have the ability to modify a type, but you want to create a reference to it.

> The `ExternalReferences` configuration will override any `[Id]` attributes.
{: .prompt-warning }

```c#
var config = new SchemaGeneratorConfiguration
{
    ExternalReferences = 
    {
        [typeof(DateTime)] = "https://docs.json-everything.net/date-time"
    }
}
```

Now when we generate a schema for

```c#
class Person
{
    // ...
    public DateTime BirthDate { get; set; }
}
```

we'll get a reference for `DateTime` instead of a schema.

```jsonc
{
  "type": "object",
  "properties": {
    // ...
    "BirthDate": { "$ref": "https://docs.json-everything.net/date-time" }
  }
}
```

### XML comment support

In addition to the explicit attributes above, the XML comment `<Summary>` element can be configured to render to a `description` keyword.  Because .Net saves this information into an external XML file instead of into the reflection data, you'll need to have a configuration object and register the XML filename.

```c#
var config = new SchemaGeneratorConfiguration();
// MyModel is any type from the assembly.  A single registration will
// cover the entire assembly.
config.RegisterXmlCommentFile<MyModel>("MyAssembly.xml");

var schema = new JsonSchemaBuilder.FromType<MyModel>(config).Build();
```

> Explicitly using the `[Description]` attribute will override XML comments, and XML comments on members will override XML comments on types.
{: .prompt-info }

> It has been noted by a user that this extension method can be useful if the XML comments file is adjacent to the assembly in the file system.
>
> ```c#
> public static void RegisterXmlCommentFile<T>(this SchemaGeneratorConfiguration configuration)
> {
>     configuration.RegisterXmlCommentFile<T>(typeof(T).Assembly.Location.Replace(".dll", ".xml"))
> }
> ```
>
> This will likely be added in a future version.
{: .prompt-tip }

### Nullability {#schema-schemagen-nullability}

There is a discrepancy between how .Net does validation and how JSON Schema does validation that centers primarily around nullable types and the `[Required]` attribute.

Those familiar with .Net validation will recognize that having `[Required]` on your models will also protect against null values when deserializing.  However, JSON Schema separates these two concepts, and this library strives to align with JSON Schema in order to give the most flexibility.

To this end, the `[Required]` attribute will only be represented in generated schemas in the `required` keyword.

As of v5 of this library, nullability follows the code as closely as possible, using the `[Nullable]` attribute as an override.  If a property is declared as nullable (either value or reference type), it will be generated as such.  Applying `[Nullable(false)]` to a nullable property will disable this behavior, while applying `[Nullable(true)]` (or just `[Nullable]`) to a non-nullable property will force nullability in the schema. 

### Property naming {#schema-schemagen-property-names}

In addition to the `[JsonPropertyName]` attribute, `SchemaGeneratorConfiguration.PropertyNameResolver` allows you to define a custom method for altering property names from your code into the schema. The system will adjust property names accordingly.

```C#
SchemaGeneratorConfiguration config = new()
{
  // All property names will be lowercase!
  PropertyNameResolver = x => x.Name.ToLower()
};
```

For your convenience, the `PropertyNameResolvers` static class defines a few commonly-used conventions:

| Resolver                               | Example             |
|----------------------------------------|---------------------|
| `PropertyNameResolvers.AsDeclared`     | `MyProperty`        |
| `PropertyNameResolvers.CamelCase`      | `camelCase`         |
| `PropertyNameResolvers.PascalCase`     | `PascalCase`        |
| `PropertyNameResolvers.KebabCase`      | `kebab-case`        |
| `PropertyNameResolvers.UpperKebabCase` | `UPPER-KEBAB-CASE`  |
| `PropertyNameResolvers.SnakeCase`      | `snake_case`        |
| `PropertyNameResolvers.LowerSnakeCase` | `snake_case`        |
| `PropertyNameResolvers.UpperSnakeCase` | `UPPER_SNAKE_CASE`  |

They can be applied directly to the configuration property:

```c#
SchemaGeneratorConfiguration config = new()
{
  PropertyNameResolver = PropertyNameResolvers.CamelCase
};
```

Note that the `[JsonPropertyName]` attribute takes precedence, so you can still use this to get custom naming when you've configured a method.

### Additional built-in support {#schema-schemagen-built-in}

There are a couple advanced features that bear mentioning.

First, the system does have some loop detection logic in order to support self-referencing or loop-referencing types.

Secondly, the system will collect type subschemas into a `$defs` keyword at the root.  The locations with these common subschemas will be replaced by a `$ref` that points to the appropriate entry in `$defs`.  When a definition is only referenced in one location, that definition will be re-integrated into the reference location.  For example, instead of

```json
{
  "type": "object",
  "properties": {
    "foo": { "$ref": "#/$defs/listOfString" }
  },
  "$defs": {
    "listOfString": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

you'll get

```json
{
  "type": "object",
  "properties": {
    "foo": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

Generating a properly descriptive-while-terse name is generally hard.  This library makes a fair attempt at it, generating names like `myType` for `MyType` and `arrayOfInteger` for `int[]` or `List<int>`.  If this proves insufficient for your needs, implement your own naming as an `ITypeNameGenerator` and assign it to `SchemaGeneratorConfiguration.TypeNameGenerator`.

> If you only want to handle specific types in your generator and are happy with the library's generation for others, simply return null from your generator and the library's generation will be used.
{: .prompt-tip }

To add a `$schema` keyword to generated schemas identifying the dialect, set `SchemaGeneratorConfiguration.DefaultDialect` to the appropriate URI.

## Extending support {#schema-schemagen-extension}

The above will work most of the time, but occasionally you may find that you need some additional support.  Happily, the library is configured for you to provide that support yourself.

There are four areas that can be utilized in order to get the results you're after.

- Generators
- Intents
- Attributes
- Refiners

These do not _all_ need to be implemented.

### Generators {#schema-schemagen-generators}

These are the first phase of generation.  When encountering a type, the system will find the first registered generator that can handle that type.  The generator then creates keyword intents (see "Intents" below).  The supported types list above is merely a list of the built-in generators.

To create a new generator, you'll need to implement the `ISchemaGenerator` interface.  To register it globally, use `GeneratorRegistry.Register()`, which inserts it at the top of the list.  To restrict it to a specific configuration instance, add it to `SchemaGeneratorConfiguration.Generators` instead.

> Registration order matters: last registered wins.  If multiple generators can handle a given type, the one registered last will be used.
{: .prompt-warning }

This class doesn't need to be complex.  Here's the implementation for the `BooleanSchemaGenerator`:

```c#
internal class BooleanSchemaGenerator : ISchemaGenerator
{
    public bool Handles(Type type)
    {
        return type == typeof(bool);
    }

    public void AddConstraints(SchemaGenerationContextBase context)
    {
        context.Intents.Add(new TypeIntent(SchemaValueType.Boolean));
    }
}
```

Very simple.  It says that it handles booleans and then it does.

To explain _how_ it does, we need to discuss intents.

### The Context Object {#schema-schemagen-context}

The context holds all of the data you need to determine which intents need to be applied.  It is defined by a base class, `SchemaGenerationContextBase`, and two derivations, `TypeGenerationContext` and `MemberGenerationContext`.

`TypeGenerationContext` represents generation of just a type (including attributes present on the type itself), whereas `MemberGenerationContext` represents generation of an object member, which will have a type (and its attributes) _and_ possibly additional attributes as a member.

> `MemberGenerationContext` will only be created if there are _handled_ attributes; attributes which are unhandled will be ignored, so two properties with the same type, but different sets of unhandled custom attributes will receive the same context object.  See the Attributes section below for more on handling custom attributes.
{: .prompt-warning }

The data exposed by contexts are:

- `Type` - the type for which a schema is being generated
- `Intents` - the collection of intents that represent this type

Each context also exposes an `Apply()` method that builds and returns a `JsonSchemaBuilder` with all intents applied.

The class also exposes two static instances, `True` and `False`, which represent boolean schemas.

`MemberGenerationContext` also defines:

- `BasedOn` - the `TypeGenerationContext` on which this member context builds
- `Attributes` - additional attributes defined on the member
- `NullableRef` - true when the member is declared as a nullable reference type
- `Parameter` - the index of the generic type argument this member applies to; -1 indicates the root type

### Intents {#schema-schemagen-intents}

The `JsonSchema` type and its keywords are immutable.  So even if we _could_ get to the keyword list inside the `JsonSchemaBuilder`, we wouldn't be able to edit the keywords to perform optimizations.

Happily, this has led to a new type that mimics keywords to hold their data until the keywords are ready to be built.  That new type is the keyword intent, manifested in this library by the `ISchemaKeywordIntent` interface.

The intent is keyword-specific and holds the data needed to actually build the keyword.

Once the system has analyzed the type and collected all of the intents, it extracts any common subschemas into a `$defs` intent, then applies them to the builder that was provided at the beginning of the process.  This application of the intents generates the keywords.

Most intents are pretty simple to implement.  Here's the `TypeIntent` from above:

```c#
public class TypeIntent : ISchemaKeywordIntent
{
    public SchemaValueType Type { get; set; }

    public TypeIntent(SchemaValueType type)
    {
        Type = type;
    }

    public void Apply(JsonSchemaBuilder builder) => builder.Type(Type);
}
```

See?  The `Apply()` method just takes the builder, and adds a keyword with the data that it already collected.  Pretty easy.

### Attributes {#schema-schemagen-attributes}

The other source for intents are attributes.  These are handled once the generator has completed adding the intents it needs to.

When processing, types and object properties are analyzed for the presence of any of the above attributes.  Each of the attributes can then add its intents to the context.

To create your own attribute and have it processed by the system, it'll need to implement `IAttributeHandler<T>` as well.

The attribute itself is pretty simple.  It's just a class that inherits from `Attribute`, implements `IAttributeHandler<T>`, and carries some data.  Here's `MaximumAttribute`:

```c#
[AttributeUsage(AttributeTargets.Property)]
public class MaximumAttribute : Attribute, IAttributeHandler<MaximumAttribute>
{
    public decimal Value { get; }

    public MaximumAttribute(double value)
    {
        Value = (decimal)value;
    }

    void IAttributeHandler.AddConstraints(SchemaGenerationContextBase context, Attribute attribute)
    {
        if (!context.Type.IsNumber() && !context.Type.IsNullableNumber()) return;

        context.Intents.Add(new MaximumIntent(Value));
    }
}
```

The `AddConstraints()` method works exactly the same as in the generator class.  A key difference here is that you will need to guard against unrelated types.  For instance, with `MaximumAttribute` above, it doesn't make sense to have `maximum` on a non-numeric type, so we check it before adding the intent.

> `.IsNumber()` is an extension method on `Type` that determines if it's a numeric type.  It is defined in Json.More.Net.  There are a few more of these helper extensions as well.
{: .prompt-info }

> The cast from `double` to `decimal` shown here is simplified, and its result [differs under .Net 11](#schema-schemagen-net11-rounding).  The built-in attributes take an additional `useNet10CompatibleRounding` parameter and convert using the `.ConvertToDecimal()` extension method on `double`, which is defined in `DotnetCompatibility` (_JsonSchema.Net_ v9.7.0).  Passing `true` to that method applies the .Net 10 rounding, and you can use it to offer the same option in your own attributes.
{: .prompt-warning }

The occasion may arise where you want to handle an attribute that's defined in some other assembly, and you can't make it implement `IAttributeHandler<T>`.  For these cases, just implement the handler class, and then add it using one of the `AttributeHandler.AddHandler()` static methods.  A handler can be removed using the `AttributeHandler.RemoveHandler<T>()` static method, passing the handler type for `T`.

> Some intents (e.g. `AnyOfIntent`) take `IEnumerable<ISchemaKeywordIntent[]>`.  Note that this is a collection of intent arrays.  In these cases, each array represents a separate subschema.
> 
> The confusing bit is that these also have a `params` overload that appears to just take `ISchemaKeywordIntent[]`.  However, it works the same as the non-`params` overload in that each array represents a subschema.
{: .prompt-warning }

#### Generic parameter support

In order for an attribute to be applicable to a generic parameter (as mentioned [above](#schema-schemagen-best-practices)), your attribute will need to implement the `INestableAttribute` interface, which adds a `GenericParameter` property.

> This property MUST default to -1.  The index is zero-based, so a value of -1 indicates the root type.
{: .prompt-warning }

### Refiners {#schema-schemagen-refiners}

Sometimes you may need to make minor adjustments to the generated schemas dynamically.  For this you'll need to create an implementation of `ISchemaRefiner`.

Refiners are called after all intents have been generated for each type, recursively, throughout the process.

To implement a refiner, two methods will be needed:

- `bool ShouldRun(SchemaGenerationContextBase)` which determines whether the refiner needs to run for the current generation iteration.
- `void Run(SchemaGenerationContextBase)` which makes whatever modifications are needed.

Remember that a this point, you're stil working with intents.  You can add new ones as well as modify or remove existing ones.  You really have complete freedom within a refiner.

## That's it {#schema-schemagen-conclusion}

That should get you generating schemas for all of your types.  If you come up with ideas or implement your own extensions and think they'd be handy if they were built in, feel free to open up an issue or a pull request.
