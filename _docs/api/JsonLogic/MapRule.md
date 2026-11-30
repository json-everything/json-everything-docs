---
layout: "page"
title: "MapRule Class"
bookmark: "MapRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.023"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`MapRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `map` operation.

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

