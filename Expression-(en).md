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

## Functions

Expression provides numerous functions:

### Trigonometric Functions

| Function | Description | Example |
|-|-|-|
| `Sin(x)` | Sine (radians) | `Sin(1.57)` → `1.0` |
| `Cos(x)` | Cosine (radians) | `Cos(0)` → `1.0` |
| `Tan(x)` | Tangent (radians) | `Tan(0.785)` → `1.0` |
| `Asin(x)` | Arc sine | `Asin(1)` → `1.57` |
| `Acos(x)` | Arc cosine | `Acos(1)` → `0.0` |
| `Atan(x)` | Arc tangent | `Atan(1)` → `0.785` |
| `Atan2(y, x)` | Two-argument arc tangent | `Atan2(1, 1)` → `0.785` |

### Exponential and Logarithmic Functions

| Function | Description | Example |
|-|-|-|
| `Sqrt(x)` | Square root | `Sqrt(16)` → `4.0` |
| `Pow(x, y)` | Power | `Pow(2, 3)` → `8.0` |
| `Exp(x)` | Exponential function (e^x) | `Exp(1)` → `2.718` |
| `Log(x)`, `Ln(x)` | Natural logarithm | `Log(2.718)` → `1.0` |
| `Log10(x)` | Common logarithm | `Log10(100)` → `2.0` |

### Rounding Functions

| Function | Description | Example |
|-|-|-|
| `Abs(x)` | Absolute value | `Abs(-5)` → `5.0` |
| `Floor(x)` | Round down | `Floor(3.7)` → `3.0` |
| `Ceil(x)` | Round up | `Ceil(3.2)` → `4.0` |
| `Round(x)` | Round to nearest | `Round(3.5)` → `4.0` |
| `Trunc(x)` | Get integer part | `Trunc(3.7)` → `3.0` |
| `Frac(x)` | Get fractional part | `Frac(3.7)` → `0.7` |

### Other Mathematical Functions

| Function | Description | Example |
|-|-|-|
| `Min(x, y)` | Minimum value | `Min(5, 3)` → `3.0` |
| `Max(x, y)` | Maximum value | `Max(5, 3)` → `5.0` |
| `Clamp(value, min, max)` | Clamp value to range | `Clamp(10, 0, 5)` → `5.0` |
| `Lerp(a, b, t)` | Linear interpolation | `Lerp(0, 10, 0.5)` → `5.0` |
| `Invlerp(min, max, value)` | Inverse linear interpolation | `Invlerp(0, 10, 5)` → `0.5` |
| `Sign(x)` | Get sign (-1, 0, 1) | `Sign(-5)` → `-1.0` |

### Angle Conversion Functions

| Function | Description | Example |
|-|-|-|
| `Radians(x)`, `Deg2Rad(x)` | Convert degrees to radians | `Radians(180)` → `3.14` |
| `Degrees(x)`, `Rad2Deg(x)` | Convert radians to degrees | `Degrees(3.14)` → `180.0` |

## String Functions

| Function | Description | Example |
|-|-|-|
| `HasSpace(s)` | Check if string contains spaces | `HasSpace("Hello World")` → `true` |
| `IsEmpty(s)` | Check if string is empty | | `IsEmpty("")` → `true` |
| `Contains(s, substr)` | Check if string contains substring | `Contains("Hello", "lo")` → `true` |
| `StartsWith(s, prefix)` | Check if string starts with prefix | `StartsWith("Hello", "He")` → `true` |
| `EndsWith(s, suffix)` | Check if string ends with suffix | `EndsWith("Hello", "lo")` → `true` |
| `Length(s)` | Get length of string | `Length("Hello")` → `5` |

## Type Conversion Functions

| Function | Description | Example |
|-|-|-|
| `ToString(x)` | Convert to string | `ToString(3)` → `"3"` |
| `ToInt(x)` | Convert string to integer | `ToInt("3.7")` → `3` |
| `ToFloat(x)` | Convert to floating point number | `ToFloat("5")` → `5.0` | |
| `ToBool(x)` | Convert to boolean | `ToBool("1")` → `true` |
| `ToVector2(x)` | Convert to Vector2D | `ToVector2("X=3 Y=4")` → `[3.0, 4.0]` |
| `ToVector3(x)` | Convert to Vector3D | `ToVector3("X=1 Y=2 Z=3")` → `[1.0, 2.0, 3.0]` |

## Editor Functions (Not available at runtime)

| Function | Description | Example |
|-|-|-|
| `IsReadOnlyVariable(var)` | Check if variable is read-only | `IsReadOnlyVariable("{System::PlatformName}")` → `true` |
| `IsWritableVariable(var)` | Check if variable is writable | `IsWritableVariable("{User::Score}")` → `true` |
| `GetVariableDefaultValue(var)` | Get default value of variable as string | `GetVariableDefaultValue("{User::PlayerName}")` → `"Player1"` |
| `GetVariableType(var)` | Get type of variable | `GetVariableType("{User::Health}")` → `"Integer"` |
| `IsSingleVariable(var)` | Check if variable is a single variable | `IsSingleVariable("{User::Level}")` → `true` |
| `HasVariable(var)` | Check if variable exists | `HasVariable("test: {System::LanguageIndex}")` → `true` |
| `IsScenarioGuidOrPath(s)` | Check if scenario GUID or path exists | `IsScenarioGuidOrPath("/Game/Scenarios/Intro")` → `true` |
| `IsCalledFromMacro()` | Check if called from macro | `IsCalledFromMacro()` → `false` |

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
