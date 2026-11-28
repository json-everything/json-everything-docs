---
layout: "page"
title: "PathSegment Class"
bookmark: "PathSegment"
permalink: "/api/JsonPath.Net/:title/"
order: "10.08.025"
---
**Namespace:** Json.Path

**Inheritance:**
`PathSegment`
 🡒 
`object`

**Implemented interfaces:**

- IEquatable\<PathSegment\>

Represents a single path segment, generally indicated in the path by square brackets `[]`.

## Properties

| Name | Type | Summary |
|---|---|---|
| **IsRecursive** | bool | Indicates whether the segment is evaluated as a recursive descent operation. |
| **IsShorthand** | bool | Indicates whether the segment is represented in its shorthand form (e.g. `.foo` instead of `['foo']`). |
| **Selectors** | ISelector[] | Gets the collection of selectors present in the path. |

## Methods

### BuildString(StringBuilder builder)

Builds a string representation using a **System.Text.StringBuilder**.

#### Declaration

```c#
public void BuildString(StringBuilder builder)
```

| Parameter | Type | Description |
|---|---|---|
| builder | StringBuilder | A string builder. |


### Equals(PathSegment other)

Indicates whether the current **Json.Path.PathSegment** is equal to another **Json.Path.PathSegment**.

#### Declaration

```c#
public bool Equals(PathSegment other)
```

| Parameter | Type | Description |
|---|---|---|
| other | PathSegment | A **Json.Path.PathSegment** to compare with this instance. |


#### Returns

<see langword="true" /> if the current instance is equal to <paramref name="other" />; otherwise, <see langword="false" />.

#### Remarks

Shorthand syntax (**Json.Path.PathSegment.IsShorthand**) is ignored when comparing segments, so e.g. `.foo` and `['foo']` are considered equal.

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

### GetHashCode()

Serves as the default hash function.

#### Declaration

```c#
public override int GetHashCode()
```


#### Returns

A hash code for the current object.

### ToString()

Returns a string that represents the current object.

#### Declaration

```c#
public override string ToString()
```


#### Returns

A string that represents the current object.

