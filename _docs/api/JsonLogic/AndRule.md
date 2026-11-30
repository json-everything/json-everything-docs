---
layout: "page"
title: "AndRule Class"
bookmark: "AndRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.002"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`AndRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `and` operation.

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

