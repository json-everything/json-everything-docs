---
layout: "page"
title: "RuleCollection Class"
bookmark: "RuleCollection"
permalink: "/api/JsonLogic/:title/"
order: "10.11.039"
---
**Namespace:** Json.Logic.Rules

**Inheritance:**
`RuleCollection`
 🡒 
`Rule`
 🡒 
`object`

Provides a stand-in "rule" for collections of rules.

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

