### Install the JsonExcelExpressions package

Install the JsonExcelExpressions library with [NuGet](https://www.nuget.org/packages/JsonExcelExpressions/):

    dotnet add package JsonExcelExpressions

### Examples

#### Single expression

```csharp
// Create an evaluator
var evaluator = new ExpressionEvaluator();
// Evaluate an expression
var result = evaluator.Evaluate("1 + 1");
// Print the result
Console.WriteLine(result.Value); // 2
```

#### Expression on JSON object

```csharp
// Get a JSON object
var json = JObject.Parse("{x: 2, y: 3}");
// Create an evaluator
var evaluator = new ExpressionEvaluator();
// Evaluate an expression
var result = evaluator.Evaluate("x * y", json);
// Print the result
Console.WriteLine(result.Value); // 6
```

### Expression with Excel functions

```csharp
// Get a JSON object
var json = JObject.Parse("{............}");
// Create an evaluator
var evaluator = new ExpressionEvaluator();
// Evaluate an expression
var result = evaluator.Evaluate("...........", json);
// Print the result
Console.WriteLine(result.Value); // abcmn
```

### Multiple expressions

```csharp
// Get a JSON object
var json = JObject.Parse("{x: 2, y: 3}");
// Create an evaluator
var evaluator = new ExpressionEvaluator();
// Create a set of expressions
var expressions = new string[] { "x + y", "x - y" };
// Evaluate an expression
var results = evaluator.Evaluate(expressions, json);
// Print the result
foreach (var result in results)
    Console.WriteLine(result.Value); // 5, -1
```