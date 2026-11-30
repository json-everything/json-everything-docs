---
layout: "page"
title: "IRule Interface"
bookmark: "IRule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.011"
---
**Namespace:** Json.Logic

**Inheritance:**
`IRule`

Defines functionality for a model-less approach to evaluating JSON Logic rules.

## Methods

### Apply(JsonArray args, EvaluationContext context)

Applies the rule.

#### Declaration

```c#
public abstract JsonNode Apply(JsonArray args, EvaluationContext context)
```

| Parameter | Type | Description |
|---|---|---|
| args | JsonArray | The rule's arguments. |
| context | EvaluationContext | The context. |


#### Returns

The result.

