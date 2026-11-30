---
layout: "page"
title: "AddRule Class"
bookmark: "AddRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.000"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`AddRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `+` operation.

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

