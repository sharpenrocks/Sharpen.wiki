To contribute to C# Suggestions check the [open issues marked as *csharp-suggestion*](https://github.com/sharpenrocks/Sharpen/issues?q=is%3Aissue+is%3Aopen+label%3Acsharp-suggestion) or propose new ones.

C# Suggestions are implemented using [Roslyn](https://github.com/ironcev/awesome-roslyn). If you are new to Roslyn the resources listed on the [Awesome Roslyn list](https://github.com/ironcev/awesome-roslyn) should give you a good start.

Before starting developing C# Suggestions make sure to take a look at the [existing ones](https://github.com/sharpenrocks/Sharpen/tree/master/src/Sharpen.Engine/SharpenSuggestions). Your C# Suggestions should follow the same structure and naming conventions as the existing suggestions.

For each suggestion, you have to provide the corresponding [smoke tests](https://github.com/sharpenrocks/Sharpen/tree/master/tests/smoke), both positive and negative. Your smoke tests should follow the same structure and naming conventions as the existing smoke tests.

## Implementation Considerations
### Performance
In case of real-life, large solutions, the code that implements a single analysis can be called tens of thousands of times, basically once per each C# code file in the solution. Therefore we consider each suggestion implementation to be on a hot path and demand high-performance implementation.

In particular, when implementing suggestions:

- avoid creating unnecessary objects, especially arrays (lists, strings, ...).
- prefer `node.IsKind(SyntaxKind.XYZ)` over `node is XYZSyntax`.

### Structure
Ideally, whenever possible, all suggestion implementations should follow the same structure. They should be implemented as LINQ queries that filter out possible result candidates. The filters should go from less time and resource consuming toward more time and resource consuming.

A suggestion implementation should ideally look like this:

    return syntaxTree.GetRoot()
        .DescendantNodes()
        .OfType<XYZSyntax>()
        .Where(node => SomeCondition(node) && SomeOtherCondition(node))
        .Select(node => new AnalysisResult
        (
            ...
        ));

For typical examples, see [BaseUseOutVariables.cs](https://github.com/sharpenrocks/Sharpen/blob/8881cbbd78e71df5cd05e20641c7cedf17c8f9f4/src/Sharpen.Engine/SharpenSuggestions/CSharp70/OutVariables/BaseUseOutVariables.cs#L55) or [BaseUseExpressionBodyForGetOnlyMembers.cs](https://github.com/sharpenrocks/Sharpen/blob/8881cbbd78e71df5cd05e20641c7cedf17c8f9f4/src/Sharpen.Engine/SharpenSuggestions/CSharp60/ExpressionBodiedMembers/BaseUseExpressionBodyForGetOnlyMembers.cs#L21).

Here are some additional conventions to be followed:

- For slicing down the logic, use local functions instead of private methods. E.g. the `SomeCondition()` and the `SomeOtherCondition()` methods in the above example are local functions within the `Analyze()` method.