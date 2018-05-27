A big "Thanks!" to all the [Endgame](/sharpenrocks/Sharpen/wiki/Running-the-Endgame) runners of the [Sharpen v0.5.0](/sharpenrocks/Sharpen/releases/tag/v0.5.0) :-) Your efforts in ensuring Sharpen's quality are presented in the table below.

Aside of contributing to the stability of the release, the Run produced some good input as well:

- Robert Kurtanjek suggested that the "Use nameof expression in dependency property declarations" should also check for other dependency property registration methods like e.g [RegisterReadOnly()](https://msdn.microsoft.com/en-us/library/ms597499%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396) and not only for Register().
- Sriman Saswat Suvankar pointed out the performance issue when expanding result nodes with 10+ thousand subnodes. This is [a known performance issue](https://github.com/sharpenrocks/Sharpen/blob/62e734e09000060361d21447bc0ce4302e7e8b7c/src/Sharpen.VisualStudioExtension/ToolWindows/AnalysisResultTreeViewBuilders/BaseAnalysisResultTreeViewBuilder.cs#L9) I decided to ignore so far. But obviously, performance will have to gain more importance in the future releases.

| Runner           | Visual Studio        | .NET      | Smoke Tests | Hibernate | Own Project | Trying it out |
| ---------------- | ---------------------------- | ----------------------------| --------------------- | ---------- | ----------- | ------------- |
| [Andrej Matijević](https://twitter.com/andrej00004) | Community 2017 15.7.2+27703.2018 | 4.7.03056 | ✓ | ✓ | ✓ | ✓ |
| Berislav Nižić   | Community 2017 15.4.3+27004.2008 | 4.7.03056 | ✓ | ✓ | ✓ | ✓ |
| Robert Kurtanjek   | Enterprise 2017 15.7.1+27703.2000 | 4.6.01586 | ✓ | ✓ | ✓ | ✓ |
| [Sriman Saswat Suvankar](http://codegatha.in/) | Community 2017 15.4.4+27004.2009 | 4.7.02556 | ✓ | ✓ | ✓ | ✓ |