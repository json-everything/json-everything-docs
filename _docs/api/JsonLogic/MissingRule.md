---
layout: "page"
title: "MissingRule Class"
bookmark: "MissingRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.027"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`MissingRule`
 🡒 
`Rule`
 🡒 
`object`

**Implemented interfaces:**

- IRule

Handles the `missing` operation.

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

