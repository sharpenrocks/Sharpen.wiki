To contribute to C# Suggestions check the [open issues marked as *csharp-suggestion*](https://github.com/sharpenrocks/Sharpen/issues?q=is%3Aissue+is%3Aopen+label%3Acsharp-suggestion) or propose new ones.

C# Suggestions are implemented using [Roslyn](https://github.com/ironcev/awesome-roslyn). If you are new to Roslyn the resources listed on the [Awesome Roslyn list](https://github.com/ironcev/awesome-roslyn) should give you a good start.

Before starting developing C# Suggestions make sure to take a look at the [existing ones](https://github.com/sharpenrocks/Sharpen/tree/master/src/Sharpen.Engine/SharpenSuggestions). Your C# Suggestions should follow the same structure and naming conventions as the existing suggestions.

For each suggestion, you have to provide the corresponding [smoke tests](https://github.com/sharpenrocks/Sharpen/tree/master/tests/smoke), both positive and negative. Your smoke tests should follow the same structure and naming conventions as the existing smoke tests.