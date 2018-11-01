Once analysis is finished, its results will appear in the "Sharpen Results" tool window, as shown on the image below.

![Sharpen Results tool window](/sharpenrocks/Sharpen/wiki/images/sharpen-results-tool-window.png)

The suggestions are displayed in a tree consisting of the following levels:

- C# version (e.g. C# 5.0)
- C# feature (e.g. Async and await)
- Suggestion (e.g. Await equivalent asynchronous method)
- File in which suggestions are found
- Peace of code in the file to which the suggestion applies

The numbers in brackets indicate how many suggestions are available on every level.

Double-clicking or pressing enter or space on a piece of code in the tree will open the corresponding file and position the cursor to that piece of code.

The following features are some of the major enhancements planned for the future versions of the Sharpen Results tool window:

- Possibility to filter suggestions by various criteria
- Possibility to choose among different ordering schemes (e.g. Project -> C# feature -> Suggestion)
- Possibility to run or re-run analysis directly from the results window