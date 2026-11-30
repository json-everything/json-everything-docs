---
layout: "page"
title: "CatRule Class"
bookmark: "CatRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.004"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`CatRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `cat` operation.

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

