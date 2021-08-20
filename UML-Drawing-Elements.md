# Overview

# CSS Attributes


# Submitted Answers
These are the important submitted answers data that can be retrieved from a student submission. These are not extensive, if you would like to see a the full submitted answer you can turn on debug mode on a specific question and look under `associated data`. You will see the JSON data under the name of your PL-drawing css tag. 

## Base custom element
Each custom element will have the following in it's submitted answer.
| Attribute Name | type | Description |
|---|---|---|
| `id` | int | Id of element |
| `gradingName` | string | Type of PL element |

## pl-uml-class
| Attribute Name | type | Description |
|---|---|---|
| `className` | int | The name of the UML class. |
| `attributes` | int | Attributes in the UML class. |
| `methods` | string | Methods in the UML class. |

## pl-poly-line
| Attribute Name | type | Description |
|---|---|---|
| `snapData` | list of int | Ids of object snapped to. Goes in the order [end1, end2], null is placed in either position if not snapped to an object. |
| `vertices` | list of dict | Coordinates of each vertex.|
| `umlLineType` | string | Type of UML line. |
| `end1Shape` and `end2Shape` | string | Type of shape at the endpoint ex. "triangle" |
| `end1Fill` and `end1Fill| string | Fill color of endpoint (may not always be a hex number) |
| `dashed` | boolean | True if dashed |

## pl-constraint
| Attribute Name | type | Description |
|---|---|---|
| `constraintType` | string | The type of the key, options are: `1..1`, `1..*`, `0..1`, `0..*` |
| `snapData` | dict | A dictionary of `id` and `endpoint`. Id of line and which endpoint it is snapped to. |

 snapData Dictionary for constraint
| Attribute Name | type | Description |
|---|---|---|
| `id` | int | Id of line snapped to |
| `endpoint` | int | Endpoint snapped to. `0` for left `1` for right. 