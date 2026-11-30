---
layout: "page"
title: "OrRule Class"
bookmark: "OrRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.036"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`OrRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `or` operation.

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

