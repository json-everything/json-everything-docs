---
layout: "page"
title: "JsonPath Class"
bookmark: "JsonPath"
permalink: "/api/JsonPath.Net/:title/"
order: "10.08.009"
---
**Namespace:** Json.Path

**Inheritance:**
`JsonPath`
 🡒 
`object`

**Implemented interfaces:**

- IEquatable\<JsonPath\>

Represents a JSON Path.

## Properties

| Name | Type | Summary |
|---|---|---|
| **IsSingular** | bool | Gets whether the path is a singular path.  That is, it can only return a nodelist containing at most a single value. |
| **Root** | JsonPath | Gets a JSON Path with only a global root and no selectors, namely `$`. |
| **Scope** | PathScope | Gets the scope of the path. |
| **Segments** | PathSegment[] | Gets the segments of the path. |

## Methods

### Append(string name)

Appends a new segment with the specified name to the current JSON path and returns the resulting path.

#### Declaration

```c#
public JsonPath Append(string name)
```

| Parameter | Type | Description |
|---|---|---|
| name | string | The name of the segment to append to the JSON path. This value cannot be null or empty. |


#### Returns

A new instance of the JsonPath class that includes the appended segment.

#### Remarks

This method can be used to build more complex JSON paths by successively appending named segments.
            The original JsonPath instance remains unchanged; this method returns a new instance with the additional

### Append(int index)

Appends an array index selector to the current JSON path, enabling access to a specific element within a JSON
array.

#### Declaration

```c#
public JsonPath Append(int index)
```

| Parameter | Type | Description |
|---|---|---|
| index | int | The zero-based index of the element to select from the array. Must be within the bounds of the target array. |


#### Returns

A new JsonPath instance that includes the appended index selector.

#### Remarks

Use this method to navigate to a particular element in a JSON array by its index. Supplying an

### Append(PathSegment segment)

Appends an existing **Json.Path.PathSegment** to the current JSON path and returns the resulting path.

#### Declaration

```c#
public JsonPath Append(PathSegment segment)
```

| Parameter | Type | Description |
|---|---|---|
| segment | PathSegment | The segment to append. |


#### Returns

A new **Json.Path.JsonPath** instance that includes the appended segment.

### Append(IEnumerable\<PathSegment\> segments)

Appends a sequence of **Json.Path.PathSegment** instances to the current JSON path and returns the resulting path.

#### Declaration

```c#
public JsonPath Append(IEnumerable<PathSegment> segments)
```

| Parameter | Type | Description |
|---|---|---|
| segments | IEnumerable\<PathSegment\> | The segments to append. |


#### Returns

A new **Json.Path.JsonPath** instance that includes the appended segments.

### Append(JsonPath path)

Appends all segments of another **Json.Path.JsonPath** to the current JSON path and returns the resulting path.

#### Declaration

```c#
public JsonPath Append(JsonPath path)
```

| Parameter | Type | Description |
|---|---|---|
| path | JsonPath | The path whose segments will be appended. |


#### Returns

A new **Json.Path.JsonPath** instance that includes the appended path's segments.

### BuildString(StringBuilder builder)

Builds a string representation of the path using a **System.Text.StringBuilder**.

#### Declaration

```c#
public void BuildString(StringBuilder builder)
```

| Parameter | Type | Description |
|---|---|---|
| builder | StringBuilder | The string builder. |


### EndsWith(JsonPath suffix)

Determines whether the current **Json.Path.JsonPath** ends with the specified <paramref name="suffix" />.

#### Declaration

```c#
public bool EndsWith(JsonPath suffix)
```

| Parameter | Type | Description |
|---|---|---|
| suffix | JsonPath | The suffix path to compare against the end of this path. |


#### Returns

<see langword="true" /> if this path has the same scope and ends with all segments of <paramref name="suffix" />; otherwise, <see langword="false" />.

### Equals(JsonPath other)

Indicates whether the current **Json.Path.JsonPath** is equal to another **Json.Path.JsonPath**.

#### Declaration

```c#
public bool Equals(JsonPath other)
```

| Parameter | Type | Description |
|---|---|---|
| other | JsonPath | A **Json.Path.JsonPath** to compare with this instance. |


#### Returns

<see langword="true" /> if the current instance is equal to <paramref name="other" />; otherwise, <see langword="false" />.

### Equals(object obj)

Determines whether the specified object is equal to the current object.

#### Declaration

```c#
public override bool Equals(object obj)
```

| Parameter | Type | Description |
|---|---|---|
| obj | object | The object to compare with the current object. |


#### Returns

<see langword="true" /> if the specified object is equal to the current object; otherwise, <see langword="false" />.

### Evaluate(JsonNode root, PathEvaluationOptions options)

Evaluates the path against a JSON instance.

#### Declaration

```c#
public PathResult Evaluate(JsonNode root, PathEvaluationOptions options)
```

| Parameter | Type | Description |
|---|---|---|
| root | JsonNode | The root of the JSON instance. |
| options | PathEvaluationOptions | Evaluation options. |


#### Returns

The results of the evaluation.

### GetHashCode()

Serves as the default hash function.

#### Declaration

```c#
public override int GetHashCode()
```


#### Returns

A hash code for the current object.

### Parse(string source, PathParsingOptions options)

Parses a **Json.Path.JsonPath** from a string.

#### Declaration

```c#
public static JsonPath Parse(string source, PathParsingOptions options)
```

| Parameter | Type | Description |
|---|---|---|
| source | string | The source string. |
| options | PathParsingOptions | (optional) The parsing options. |


#### Returns

The parsed path.

### StartsWith(JsonPath prefix)

Determines whether the current **Json.Path.JsonPath** starts with the specified <paramref name="prefix" />.

#### Declaration

```c#
public bool StartsWith(JsonPath prefix)
```

| Parameter | Type | Description |
|---|---|---|
| prefix | JsonPath | The prefix path to compare against the start of this path. |


#### Returns

<see langword="true" /> if this path has the same scope and starts with all segments of <paramref name="prefix" />; otherwise, <see langword="false" />.

### ToString()

Returns a string that represents the current object.

#### Declaration

```c#
public override string ToString()
```


#### Returns

A string that represents the current object.

### TrimEnd(JsonPath suffix)

Removes the specified <paramref name="suffix" /> from the end of the current **Json.Path.JsonPath** if it matches, returning the remaining path; otherwise returns this instance unchanged.

#### Declaration

```c#
public JsonPath TrimEnd(JsonPath suffix)
```

| Parameter | Type | Description |
|---|---|---|
| suffix | JsonPath | The suffix path to remove. |


#### Returns

A new **Json.Path.JsonPath** with <paramref name="suffix" /> removed, or this instance if it does not end with <paramref name="suffix" />.

### TrimStart(JsonPath prefix)

Removes the specified <paramref name="prefix" /> from the start of the current **Json.Path.JsonPath** if it matches, returning the remaining path; otherwise returns this instance unchanged.

#### Declaration

```c#
public JsonPath TrimStart(JsonPath prefix)
```

| Parameter | Type | Description |
|---|---|---|
| prefix | JsonPath | The prefix path to remove. |


#### Returns

A new **Json.Path.JsonPath** with <paramref name="prefix" /> removed, or this instance if it does not start with <paramref name="prefix" />.

### TryParse(string source, out JsonPath path, PathParsingOptions options)

Parses a **Json.Path.JsonPath** from a string.

#### Declaration

```c#
public static bool TryParse(string source, out JsonPath path, PathParsingOptions options)
```

| Parameter | Type | Description |
|---|---|---|
| source | string | The source string. |
| options | out JsonPath | (optional) The parsing options. |
| path | PathParsingOptions | The parsed path, if successful; otherwise null. |


#### Returns

True if successful; otherwise false.

### TryTrimEnd(JsonPath suffix, out JsonPath trimmed)

Attempts to remove the specified <paramref name="suffix" /> from the end of the current **Json.Path.JsonPath**.

#### Declaration

```c#
public bool TryTrimEnd(JsonPath suffix, out JsonPath trimmed)
```

| Parameter | Type | Description |
|---|---|---|
| suffix | JsonPath | The suffix path to remove. |
| trimmed | out JsonPath | When this method returns \<see langword="true" /\>, contains the remaining path; otherwise \<see langword="null" /\>. |


#### Returns

<see langword="true" /> if this path ends with <paramref name="suffix" />; otherwise, <see langword="false" />.

### TryTrimStart(JsonPath prefix, out JsonPath trimmed)

Attempts to remove the specified <paramref name="prefix" /> from the start of the current **Json.Path.JsonPath**.

#### Declaration

```c#
public bool TryTrimStart(JsonPath prefix, out JsonPath trimmed)
```

| Parameter | Type | Description |
|---|---|---|
| prefix | JsonPath | The prefix path to remove. |
| trimmed | out JsonPath | When this method returns \<see langword="true" /\>, contains the remaining path; otherwise \<see langword="null" /\>. |


#### Returns

<see langword="true" /> if this path starts with <paramref name="prefix" />; otherwise, <see langword="false" />.

