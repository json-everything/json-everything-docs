---
layout: "page"
title: "InRule Class"
bookmark: "InRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.010"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`InRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `in` operation.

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

