A convention-based object-object mapper for .NET.

MahhalaMapper is a fork of AutoMapper that continues development under the MahhalaMapper name. It provides a fluent configuration API and convention-based matching to map source objects to destination objects, including DTO projection and flattening scenarios.

MahhalaMapper targets .NET 8, .NET 9, and .NET 10. The public API uses the `MahhalaMapper` namespace and is designed as a drop-in replacement for AutoMapper 14 for existing applications.

New to MahhalaMapper? Check out the [[Getting Started]] page first.

The maintained documentation lives in the [MahhalaMapper repository](https://github.com/MahhalaMapper/MahhalaMapper/tree/main/docs/source).

# General Features
* [[Flattening]]
* [[Reverse Mapping and Unflattening]]
* [[Projection]]
* [[Configuration Validation]]
* [[Lists and Arrays]]
* [[Nested Mappings]]
* [[Custom Type Converters]]
* [[Custom Value Resolvers]]
* [[Null Substitution]]
* [[Before and after map actions]]
* [[Dependency Injection]]
* [[Mapping Inheritance]]
* [[Queryable Extensions]] (LINQ)
* [[Configuration]]
* [[Conditional Mapping]]
* [[Open Generics]]
* [[Understanding your mapping]]
* [Attribute mapping](https://github.com/MahhalaMapper/MahhalaMapper/blob/main/docs/source/Attribute-mapping.md)
* [Enum mapping](https://github.com/MahhalaMapper/MahhalaMapper/blob/main/docs/source/Enum-Mapping.md)
* [Value converters](https://github.com/MahhalaMapper/MahhalaMapper/blob/main/docs/source/Value-converters.md)
* [Value transformers](https://github.com/MahhalaMapper/MahhalaMapper/blob/main/docs/source/Value-transformers.md)

# Samples
The source code contains unit tests for the features listed above. Browse the [MahhalaMapper source](https://github.com/MahhalaMapper/MahhalaMapper/tree/main/src) and [documentation](https://github.com/MahhalaMapper/MahhalaMapper/tree/main/docs/source) for examples.
# Housekeeping

Install the package from [NuGet](https://www.nuget.org/packages/MahhalaMapper/):

```
dotnet add package MahhalaMapper
```

Report issues in the [MahhalaMapper GitHub repository](https://github.com/MahhalaMapper/MahhalaMapper/issues).