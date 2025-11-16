このページでは Shiden の Expression (式評価システム) について解説します。

## Expression とは

Expression は、文字列形式で記述された数式や論理式を実行時に評価するシステムです。<br>
変数の値を使った動的な計算や条件判定が可能になります。

## Expression の使用例

Expression は以下のコマンドで使用できます:

- `AssignExpression` コマンド - 式を評価して変数に代入
- `IfExpression` コマンド - if の式評価版
- `ElseIfExpression` コマンド - else if の式評価版
- `LoopWhileExpression` コマンド - while の式評価版

また、`UShidenExpressionBlueprintLibrary` の関数を使って Blueprint から直接評価することもできます。

## サポートされているデータ型

Expression では以下のデータ型がサポートされています:

| 型 | 説明 | 例 |
|-|-|-|
| Integer | 整数値 | `42`, `-10`, `0` |
| Float | 浮動小数点数 | `3.14`, `-0.5`, `2.0` |
| Boolean | 真偽値 | `true`, `false` |
| String | 文字列 | `"Hello"`, `"World"` |
| Vector2 | 2次元ベクトル | `[1.0, 2.0]` |
| Vector3 | 3次元ベクトル | `[1.0, 2.0, 3.0]` |

## 演算子

### 算術演算子

| 演算子 | 説明 | 例 |
|-|-|-|
| `+` | 加算 (文字列連結にも使用可) | `5 + 3` → `8`<br>`"Hello" + " World"` → `"Hello World"` |
| `-` | 減算 | `10 - 3` → `7` |
| `*` | 乗算 | `4 * 5` → `20` |
| `/` | 除算 | `10 / 2` → `5.0` |
| `%` | 剰余 | `10 % 3` → `1` |
| `**` | べき乗 | `2 ** 3` → `8.0` |

### 比較演算子

| 演算子 | 説明 | 例 |
|-|-|-|
| `==` | 等しい | `5 == 5` → `true` |
| `!=` | 等しくない | `5 != 3` → `true` |
| `>` | より大きい | `5 > 3` → `true` |
| `<` | より小さい | `3 < 5` → `true` |
| `>=` | 以上 | `5 >= 5` → `true` |
| `<=` | 以下 | `3 <= 5` → `true` |

### 論理演算子

| 演算子 | 説明 | 例 |
|-|-|-|
| `&&` | 論理積 (AND) | `true && true` → `true` |
| `\|\|` | 論理和 (OR) | `true \|\| false` → `true` |
| `!` | 論理否定 (NOT) | `!true` → `false` |

### ビット演算子

| 演算子 | 説明 | 例 |
|-|-|-|
| `&` | ビット積 (AND) | `5 & 3` → `1` |
| `\|` | ビット和 (OR) | `5 \| 3` → `7` |
| `^` | ビット排他的論理和 (XOR) | `5 ^ 3` → `6` |
| `~` | ビット反転 (NOT) | `~5` → `-6` |
| `<<` | 左シフト | `5 << 1` → `10` |
| `>>` | 右シフト | `5 >> 1` → `2` |

## ベクトル演算

### Vector2 の演算

例1. ベクトルの加算
```
Expression: [10, 20] + [5, 3]
結果: [15, 23]
```

例2. ベクトルの減算
```
Expression: [10, 20] - [5, 3]
結果: [5, 17]
```

例3. ベクトルとスカラーの乗算
```
Expression: [10, 20] * 2
結果: [20, 40]
```

例4. ベクトルの除算
```
Expression: [10, 20] / 2
結果: [5, 10]
```

### Vector3 の演算

Vector3 も Vector2 と同様に演算可能です。

例. ベクトルの加算
```
Expression: [1, 2, 3] + [4, 5, 6]
結果: [5, 7, 9]
```

## 数学関数

Expression では多数の数学関数が使用できます:

### 三角関数

| 関数 | 説明 | 例 |
|-|-|-|
| `sin(x)` | サイン (ラジアン) | `sin(1.57)` → `1.0` |
| `cos(x)` | コサイン (ラジアン) | `cos(0)` → `1.0` |
| `tan(x)` | タンジェント (ラジアン) | `tan(0.785)` → `1.0` |
| `asin(x)` | アークサイン | `asin(1)` → `1.57` |
| `acos(x)` | アークコサイン | `acos(1)` → `0.0` |
| `atan(x)` | アークタンジェント | `atan(1)` → `0.785` |
| `atan2(y, x)` | 2引数アークタンジェント | `atan2(1, 1)` → `0.785` |

### 指数・対数関数

| 関数 | 説明 | 例 |
|-|-|-|
| `sqrt(x)` | 平方根 | `sqrt(16)` → `4.0` |
| `pow(x, y)` | べき乗 | `pow(2, 3)` → `8.0` |
| `exp(x)` | 指数関数 (e^x) | `exp(1)` → `2.718` |
| `log(x)`, `ln(x)` | 自然対数 | `log(2.718)` → `1.0` |
| `log10(x)` | 常用対数 | `log10(100)` → `2.0` |

### 丸め関数

| 関数 | 説明 | 例 |
|-|-|-|
| `abs(x)` | 絶対値 | `abs(-5)` → `5.0` |
| `floor(x)` | 切り捨て | `floor(3.7)` → `3.0` |
| `ceil(x)` | 切り上げ | `ceil(3.2)` → `4.0` |
| `round(x)` | 四捨五入 | `round(3.5)` → `4.0` |
| `trunc(x)` | 整数部分を取得 | `trunc(3.7)` → `3.0` |
| `frac(x)` | 小数部分を取得 | `frac(3.7)` → `0.7` |

### その他の数学関数

| 関数 | 説明 | 例 |
|-|-|-|
| `min(x, y)` | 最小値 | `min(5, 3)` → `3.0` |
| `max(x, y)` | 最大値 | `max(5, 3)` → `5.0` |
| `clamp(value, min, max)` | 値を範囲内に制限 | `clamp(10, 0, 5)` → `5.0` |
| `lerp(a, b, t)` | 線形補間 | `lerp(0, 10, 0.5)` → `5.0` |
| `invlerp(min, max, value)` | 逆線形補間 | `invlerp(0, 10, 5)` → `0.5` |
| `sign(x)` | 符号を取得 (-1, 0, 1) | `sign(-5)` → `-1.0` |

### 角度変換関数

| 関数 | 説明 | 例 |
|-|-|-|
| `radians(x)`, `deg2rad(x)` | 度をラジアンに変換 | `radians(180)` → `3.14` |
| `degrees(x)`, `rad2deg(x)` | ラジアンを度に変換 | `degrees(3.14)` → `180.0` |

## 変数の参照

Expression 内で変数を参照するには `{}` で囲みます。<br>
なお、変数の場合は文字列であってもダブルクオーテーションで囲む必要はありません。

User Variable の参照
```
{VariableName}
```

System Variable の参照
```
{System::VariableName}
```

Local Variable の参照
```
{Local::VariableName}
```

Predefined Variable の参照
```
{Predefined::VariableName}
```

## 型変換

### 暗黙的な型変換

Expression は必要に応じて自動的に型を変換します。

例1. 整数と浮動小数点数の演算
```
Expression: 5 + 3.0
結果: 8.0 (浮動小数点数)
```

例2. 数値と真偽値
```
Expression: true + 1
結果: 2 (true は 1 として扱われる)

Expression: false + 1
結果: 1 (false は 0 として扱われる)
```

例3. 数値から真偽値への変換（If 文などで）
```
0 は false、それ以外は true として扱われます
```

### 文字列連結

`+` 演算子で文字列を連結できます。片方が文字列の場合、もう片方も文字列に変換されます。

例1. 文字列と数値の連結
```
Expression: "Score: " + 100
結果: "Score: 100"
```

例2. 複数の連結
```
Expression: "Player " + 1 + " wins"
結果: "Player 1 wins"
```

## エスケープシーケンス

文字列リテラル内で以下のエスケープシーケンスが使用できます:

| エスケープ | 説明 |
|-|-|
| `\n` | 改行 |
| `\t` | タブ |
| `\r` | キャリッジリターン |
| `\\` | バックスラッシュ |
| `\"` | ダブルクォート |

### エスケープシーケンスの例

例1. 改行を含む文字列
```
Expression: "Line 1\nLine 2"
結果: Line 1
      Line 2
```

例2. ダブルクォートを含む文字列
```
Expression: "Say \"Hello\""
結果: Say "Hello"
```

## Blueprint での使用

Expression システムは Blueprint からも使用できます。<br>
`UShidenExpressionBlueprintLibrary` クラスが以下の関数を提供します:

### 通常版（変数置換あり）

| 関数名 | 説明 |
|-|-|
| `TryEvaluateExpressionInteger` | 式を評価して整数値を取得 |
| `TryEvaluateExpressionFloat` | 式を評価して浮動小数点数を取得 |
| `TryEvaluateExpressionBoolean` | 式を評価して真偽値を取得 |
| `TryEvaluateExpressionString` | 式を評価して文字列を取得 |
| `TryEvaluateExpressionVector2` | 式を評価して Vector2D を取得 |
| `TryEvaluateExpressionVector3` | 式を評価して Vector を取得 |
| `TryValidateExpression` | 式の構文が正しいかを検証 |

これらの関数は式の中に含まれる `{変数名}` を実際の変数の値に置き換えてから評価を行います。<br>
`ProcessName` パラメータには対象のプロセス名を指定します（通常は "Default"）。

### Raw版（変数置換なし）

| 関数名 | 説明 |
|-|-|
| `TryEvaluateExpressionIntegerRaw` | 式をそのまま評価して整数値を取得 |
| `TryEvaluateExpressionFloatRaw` | 式をそのまま評価して浮動小数点数を取得 |
| `TryEvaluateExpressionBooleanRaw` | 式をそのまま評価して真偽値を取得 |
| `TryEvaluateExpressionStringRaw` | 式をそのまま評価して文字列を取得 |
| `TryEvaluateExpressionVector2Raw` | 式をそのまま評価して Vector2D を取得 |
| `TryEvaluateExpressionVector3Raw` | 式をそのまま評価して Vector を取得 |

Raw版の関数は変数置換を行わず、式をそのまま評価します。<br>
変数を使用しない単純な計算や、すでに変数を置き換え済みの式を評価する場合に使用します。

### 戻り値

すべての関数は評価に成功した場合に `true` を返し、失敗した場合は `false` を返して `ErrorMessage` にエラー内容を設定します。

## 注意事項

### ゼロ除算

ゼロで除算しようとするとエラーになります。

例
```
Expression: 10 / 0
結果: エラー "Division by zero"
```

### 関数の引数範囲

一部の関数は引数の範囲に制限があります。

例1. 平方根の引数
```
Expression: sqrt(-1)
結果: エラー "sqrt: argument must be non-negative"
```

例2. 対数の引数
```
Expression: log(0)
結果: エラー "log: argument must be positive"

Expression: log10(-5)
結果: エラー "log10: argument must be positive"
```

### 浮動小数点数の比較

浮動小数点数の等価比較では、内部的に微小な誤差を考慮した比較が行われます。

例
```
Expression: 0.1 + 0.2 == 0.3
結果: true (誤差を考慮して比較)
```

### Vector の比較制限

Vector 型では `==` と `!=` のみがサポートされ、大小比較 (`>`, `<`, `>=`, `<=`) はサポートされていません。

例1. サポートされている比較
```
Expression: [1, 2] == [1, 2]
結果: true

Expression: [1, 2] != [3, 4]
結果: true
```

例2. サポートされていない比較
```
Expression: [1, 2] > [0, 1]
結果: エラー
```
