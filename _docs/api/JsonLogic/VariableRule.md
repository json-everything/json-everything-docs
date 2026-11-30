---
layout: "page"
title: "VariableRule Class"
bookmark: "VariableRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.047"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`VariableRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `var` operation.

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

