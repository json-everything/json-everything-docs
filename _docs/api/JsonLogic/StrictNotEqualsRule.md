---
layout: "page"
title: "StrictNotEqualsRule Class"
bookmark: "StrictNotEqualsRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.044"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`StrictNotEqualsRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `!==` operation.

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

