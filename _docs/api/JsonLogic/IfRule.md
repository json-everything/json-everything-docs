---
layout: "page"
title: "IfRule Class"
bookmark: "IfRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.008"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`IfRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `if` and `?:` operations.

## Methods

### Apply(JsonNode data)

Applies the rule to the input data.

#### Declaration

```c#
public override JsonNode Apply(JsonNode data)
```

| Parameter | Type | Description |
|---|---|---|
| data | JsonNode | The input data. |


#### Returns

The result of the rule.

