---
layout: "page"
title: "LiteralRule Class"
bookmark: "LiteralRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.017"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`LiteralRule`
 🡒 
`Rule`
 🡒 
`object`

Provides a stand-in "rule" for literal values.

## Remarks

This is not exactly part of the specification, but it helps things in this library.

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

