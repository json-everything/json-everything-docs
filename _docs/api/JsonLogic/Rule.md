---
layout: "page"
title: "Rule Class"
bookmark: "Rule"
permalink: "/api/JsonLogic/:title/"
order: "10.11.038"
---
**Namespace:** Json.Logic

**Inheritance:**
`Rule`
 🡒 
`object`

Provides a base class for rules.

## Methods

### Apply(JsonNode data)

Applies the rule to the input data.

#### Declaration

```c#
public abstract JsonNode Apply(JsonNode data)
```

| Parameter | Type | Description |
|---|---|---|
| data | JsonNode | The input data. |


#### Returns

The result of the rule.

