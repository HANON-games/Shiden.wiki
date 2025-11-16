This page explains Shiden's Expression (expression evaluation system).

## What is Expression

Expression is a system that evaluates mathematical and logical expressions written in string format at runtime. It enables dynamic calculations and conditional judgments using variable values.

## Expression Usage Examples

Expression can be used with the following commands:

- `AssignExpression` command - Evaluate expression and assign to variable
- `IfExpression` command - Expression evaluation version of if
- `ElseIfExpression` command - Expression evaluation version of else if
- `LoopWhileExpression` command - Expression evaluation version of while

You can also evaluate directly from Blueprint using `UShidenExpressionBlueprintLibrary` functions.

## Supported Data Types

Expression supports the following data types:

| Type | Description | Example |
|-|-|-|
| Integer | Integer value | `42`, `-10`, `0` |
| Float | Floating point number | `3.14`, `-0.5`, `2.0` |
| Boolean | Boolean value | `true`, `false` |
| String | String | `"Hello"`, `"World"` |
| Vector2 | 2D vector | `[1.0, 2.0]` |
| Vector3 | 3D vector | `[1.0, 2.0, 3.0]` |

## Operators

### Arithmetic Operators

| Operator | Description | Example |
|-|-|-|
| `+` | Addition (also used for string concatenation) | `5 + 3` → `8`<br>`"Hello" + " World"` → `"Hello World"` |
| `-` | Subtraction | `10 - 3` → `7` |
| `*` | Multiplication | `4 * 5` → `20` |
| `/` | Division | `10 / 2` → `5.0` |
| `%` | Modulo | `10 % 3` → `1` |
| `**` | Power | `2 ** 3` → `8.0` |

### Comparison Operators

| Operator | Description | Example |
|-|-|-|
| `==` | Equal to | `5 == 5` → `true` |
| `!=` | Not equal to | `5 != 3` → `true` |
| `>` | Greater than | `5 > 3` → `true` |
| `<` | Less than | `3 < 5` → `true` |
| `>=` | Greater than or equal to | `5 >= 5` → `true` |
| `<=` | Less than or equal to | `3 <= 5` → `true` |

### Logical Operators

| Operator | Description | Example |
|-|-|-|
| `&&` | Logical AND | `true && true` → `true` |
| `\|\|` | Logical OR | `true \|\| false` → `true` |
| `!` | Logical NOT | `!true` → `false` |

### Bitwise Operators

| Operator | Description | Example |
|-|-|-|
| `&` | Bitwise AND | `5 & 3` → `1` |
| `\|` | Bitwise OR | `5 \| 3` → `7` |
| `^` | Bitwise XOR | `5 ^ 3` → `6` |
| `~` | Bitwise NOT | `~5` → `-6` |
| `<<` | Left shift | `5 << 1` → `10` |
| `>>` | Right shift | `5 >> 1` → `2` |

## Vector Operations

### Vector2 Operations

Example 1. Vector addition
```
Expression: [10, 20] + [5, 3]
Result: [15, 23]
```

Example 2. Vector subtraction
```
Expression: [10, 20] - [5, 3]
Result: [5, 17]
```

Example 3. Vector-scalar multiplication
```
Expression: [10, 20] * 2
Result: [20, 40]
```

Example 4. Vector division
```
Expression: [10, 20] / 2
Result: [5, 10]
```

### Vector3 Operations

Vector3 can be operated on in the same way as Vector2.

Example. Vector addition
```
Expression: [1, 2, 3] + [4, 5, 6]
Result: [5, 7, 9]
```

## Mathematical Functions

Expression provides numerous mathematical functions:

### Trigonometric Functions

| Function | Description | Example |
|-|-|-|
| `sin(x)` | Sine (radians) | `sin(1.57)` → `1.0` |
| `cos(x)` | Cosine (radians) | `cos(0)` → `1.0` |
| `tan(x)` | Tangent (radians) | `tan(0.785)` → `1.0` |
| `asin(x)` | Arc sine | `asin(1)` → `1.57` |
| `acos(x)` | Arc cosine | `acos(1)` → `0.0` |
| `atan(x)` | Arc tangent | `atan(1)` → `0.785` |
| `atan2(y, x)` | Two-argument arc tangent | `atan2(1, 1)` → `0.785` |

### Exponential and Logarithmic Functions

| Function | Description | Example |
|-|-|-|
| `sqrt(x)` | Square root | `sqrt(16)` → `4.0` |
| `pow(x, y)` | Power | `pow(2, 3)` → `8.0` |
| `exp(x)` | Exponential function (e^x) | `exp(1)` → `2.718` |
| `log(x)`, `ln(x)` | Natural logarithm | `log(2.718)` → `1.0` |
| `log10(x)` | Common logarithm | `log10(100)` → `2.0` |

### Rounding Functions

| Function | Description | Example |
|-|-|-|
| `abs(x)` | Absolute value | `abs(-5)` → `5.0` |
| `floor(x)` | Round down | `floor(3.7)` → `3.0` |
| `ceil(x)` | Round up | `ceil(3.2)` → `4.0` |
| `round(x)` | Round to nearest | `round(3.5)` → `4.0` |
| `trunc(x)` | Get integer part | `trunc(3.7)` → `3.0` |
| `frac(x)` | Get fractional part | `frac(3.7)` → `0.7` |

### Other Mathematical Functions

| Function | Description | Example |
|-|-|-|
| `min(x, y)` | Minimum value | `min(5, 3)` → `3.0` |
| `max(x, y)` | Maximum value | `max(5, 3)` → `5.0` |
| `clamp(value, min, max)` | Clamp value to range | `clamp(10, 0, 5)` → `5.0` |
| `lerp(a, b, t)` | Linear interpolation | `lerp(0, 10, 0.5)` → `5.0` |
| `invlerp(min, max, value)` | Inverse linear interpolation | `invlerp(0, 10, 5)` → `0.5` |
| `sign(x)` | Get sign (-1, 0, 1) | `sign(-5)` → `-1.0` |

### Angle Conversion Functions

| Function | Description | Example |
|-|-|-|
| `radians(x)`, `deg2rad(x)` | Convert degrees to radians | `radians(180)` → `3.14` |
| `degrees(x)`, `rad2deg(x)` | Convert radians to degrees | `degrees(3.14)` → `180.0` |

## Variable References

To reference variables in expressions, enclose them in `{}`.<br>
Note that variables do not need to be enclosed in double quotes even if they are strings.

User Variable reference
```
{VariableName}
```

System Variable reference
```
{System::VariableName}
```

Local Variable reference
```
{Local::VariableName}
```

Predefined Variable reference
```
{Predefined::VariableName}
```

## Type Conversion

### Implicit Type Conversion

Expression automatically converts types as needed.

Example 1. Integer and float operations
```
Expression: 5 + 3.0
Result: 8.0 (float)
```

Example 2. Number and boolean
```
Expression: true + 1
Result: 2 (true is treated as 1)

Expression: false + 1
Result: 1 (false is treated as 0)
```

Example 3. Number to boolean conversion (in If statements, etc.)
```
0 is false, everything else is true
```

### String Concatenation

The `+` operator can concatenate strings. When one side is a string, the other is converted to a string.

Example 1. String and number concatenation
```
Expression: "Score: " + 100
Result: "Score: 100"
```

Example 2. Multiple concatenation
```
Expression: "Player " + 1 + " wins"
Result: "Player 1 wins"
```

## Escape Sequences

The following escape sequences can be used in string literals:

| Escape | Description |
|-|-|
| `\n` | Newline |
| `\t` | Tab |
| `\r` | Carriage return |
| `\\` | Backslash |
| `\"` | Double quote |

### Escape Sequence Examples

Example 1. String with newline
```
Expression: "Line 1\nLine 2"
Result: Line 1
        Line 2
```

Example 2. String with double quotes
```
Expression: "Say \"Hello\""
Result: Say "Hello"
```

## Blueprint Usage

The Expression system can also be used from Blueprint.<br>
The `UShidenExpressionBlueprintLibrary` class provides the following functions:

### Standard Version (With Variable Substitution)

| Function Name | Description |
|-|-|
| `TryEvaluateExpressionInteger` | Evaluate expression and get integer value |
| `TryEvaluateExpressionFloat` | Evaluate expression and get floating point value |
| `TryEvaluateExpressionBoolean` | Evaluate expression and get boolean value |
| `TryEvaluateExpressionString` | Evaluate expression and get string value |
| `TryEvaluateExpressionVector2` | Evaluate expression and get Vector2D |
| `TryEvaluateExpressionVector3` | Evaluate expression and get Vector |
| `TryValidateExpression` | Validate expression syntax |

These functions replace `{VariableName}` in the expression with actual variable values before evaluation.<br>
Specify the target process name in the `ProcessName` parameter (usually "Default").

### Raw Version (Without Variable Substitution)

| Function Name | Description |
|-|-|
| `TryEvaluateExpressionIntegerRaw` | Evaluate expression as-is and get integer value |
| `TryEvaluateExpressionFloatRaw` | Evaluate expression as-is and get floating point value |
| `TryEvaluateExpressionBooleanRaw` | Evaluate expression as-is and get boolean value |
| `TryEvaluateExpressionStringRaw` | Evaluate expression as-is and get string value |
| `TryEvaluateExpressionVector2Raw` | Evaluate expression as-is and get Vector2D |
| `TryEvaluateExpressionVector3Raw` | Evaluate expression as-is and get Vector |

Raw version functions evaluate expressions as-is without variable substitution.<br>
Use these for simple calculations without variables or when evaluating expressions with variables already replaced.

### Return Values

All functions return `true` on successful evaluation, and return `false` with error details in `ErrorMessage` on failure.

## Precautions

### Division by Zero

Attempting to divide by zero will result in an error.

Example
```
Expression: 10 / 0
Result: Error "Division by zero"
```

### Function Argument Ranges

Some functions have restrictions on argument ranges.

Example 1. Square root argument
```
Expression: sqrt(-1)
Result: Error "sqrt: argument must be non-negative"
```

Example 2. Logarithm arguments
```
Expression: log(0)
Result: Error "log: argument must be positive"

Expression: log10(-5)
Result: Error "log10: argument must be positive"
```

### Floating Point Comparison

Equality comparison of floating point numbers internally performs comparison considering small errors.

Example
```
Expression: 0.1 + 0.2 == 0.3
Result: true (compared with error tolerance)
```

### Vector Comparison Limitations

Vector types only support `==` and `!=`, and do not support magnitude comparisons (`>`, `<`, `>=`, `<=`).

Example 1. Supported comparisons
```
Expression: [1, 2] == [1, 2]
Result: true

Expression: [1, 2] != [3, 4]
Result: true
```

Example 2. Unsupported comparisons
```
Expression: [1, 2] > [0, 1]
Result: Error
```
