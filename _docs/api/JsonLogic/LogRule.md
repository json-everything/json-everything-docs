---
layout: "page"
title: "LogRule Class"
bookmark: "LogRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.020"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`LogRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `log` operation.

## Properties

| Name | Type | Summary |
|---|---|---|
| **Logger** | ILogicLogger | Gets or sets the logger used for logic operations. |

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

