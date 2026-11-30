---
layout: "page"
title: "MoreThanEqualRule Class"
bookmark: "MoreThanEqualRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.030"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`MoreThanEqualRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `&gt;=` operation.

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

