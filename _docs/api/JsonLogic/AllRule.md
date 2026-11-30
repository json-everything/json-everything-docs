---
layout: "page"
title: "AllRule Class"
bookmark: "AllRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.001"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`AllRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `all` operation.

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

