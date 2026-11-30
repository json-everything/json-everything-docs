---
layout: "page"
title: "ReduceRule Class"
bookmark: "ReduceRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.037"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`ReduceRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `reduce` operation.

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

