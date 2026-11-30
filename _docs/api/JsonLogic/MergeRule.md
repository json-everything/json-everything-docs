---
layout: "page"
title: "MergeRule Class"
bookmark: "MergeRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.025"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`MergeRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `merge` operation.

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

