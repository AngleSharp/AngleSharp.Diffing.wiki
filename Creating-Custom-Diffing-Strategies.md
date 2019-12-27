The built-in options/strategies covers a lot of ground and will be enough for many scenarios. However, the diffing engine is pluggable with new strategies to enable custom scenarios. This page show you have to create your own.

To learn when and how the different types of strategies are used, see the [Difference Engine Internals](https://github.com/AngleSharp/AngleSharp.Diffing/wiki/Difference-Engine-Internals) page.

### Contents:
- [Understanding the strategy pipeline](#understanding-the-strategy-pipeline)
- [Creating filters strategies](#creating-filters-strategies)
- [Creating matching strategies](#creating-matching-strategies)
- [Creating comparer strategies](#creating-comparer-strategies)
- [Creating strategy libraries/collections](#creating-strategy-librariescollections)

## Understanding the strategy pipeline
The library comes with a single implementation of the `IDiffingStrategy` interface: `DiffingStrategyPipeline`.

The strategy pipeline type allows us to register filters, matchers, and comparers that it will call, one at the time, when its `Filter`, `Match`, and `Compare` methods are called by the diffing engine.

When you register strategies, you have to decide what its category is, i.e. if it is a _general_ or _specialized_ strategy. This affects the order which the pipeline invokes the strategies in. The invocation rules are as follows:

1. Strategies within the same category are invoked in the order they are added to the pipeline in.
2. _Specialized filters_ always execute **after** any generalized filters in the pipeline. That enables them to correct for the generic filters decision.
3. _Specialized matchers_ always execute **before** any generalized matchers in the pipeline. This enables the special matchers to handle special matching cases before the more simple generalized matchers process the rest.
3. _Specialized comparers_ always execute **after** any generalized comparers in the pipeline. That enables them to correct for the generic comparers decision.

## Creating filters strategies
A filter strategy are used during the filtering phase where nodes and attributes are either included or excluded from the comparison.

A filter has to have the signature that is compatible with the `FilterStrategy` delegate shown below:

```csharp
delegate FilterDecision FilterStrategy<TSource>(in TSource source, FilterDecision currentDecision);
```

The strategy you can create must return a `FilterDecision`, which can be either **Keep** or **Exclude**. The recommended structure of a filter looks like this (this is the `IgnoreCommentFilter`):

```csharp
public static FilterDecision Filter(in ComparisonSource source, FilterDecision currentDecision)
{
    // Step 1: Check if the current decision already has the outcome the filter would set
    //         if its test passes.
    if (currentDecision.IsExclude()) return currentDecision;

    // Step 2: Inspect source and decide if the current decision should be changed.
    //         If it should be changed, just return the desired decision.
    if (source.Node.NodeType == NodeType.Comment) return FilterDecision.Exclude;

    // Step 3: If the inspection did not change the current decision, just return it.
    return currentDecision;
}
```

This is an example of the filter that filters out "diff:"-attributes, i.e. attributes used in control markup to change the behaviour of the diffing engine:

```csharp
private const string DiffAttributePrefix = "diff:";

public static FilterDecision Filter(in AttributeComparisonSource source, FilterDecision currentDecision)
{
    // Step 1: Check if the current decision already has the outcome the filter would set
    //         if its test passes.
    if (currentDecision.IsExclude()) return currentDecision;

    // Step 2: Inspect source and decide if the current decision should be changed.
    //         If it should be changed, just return the desired decision.
    if (source.Attribute.Name.StartsWith(DiffAttributePrefix, StringComparison.OrdinalIgnoreCase))
        return FilterDecision.Exclude;

    // Step 3: If the inspection did not change the current decision, just return it.
    return currentDecision;
}
```

For a more complex example, see the [`TextNodeFilter`](https://github.com/AngleSharp/AngleSharp.Diffing/blob/master/src/AngleSharp.Diffing/Strategies/TextNodeStrategies/TextNodeFilter.cs). It removes empty text nodes depending on a custom `diff:whitespace` attribute and a general option set inside it during construction.

## Creating matching strategies
A matching strategy is used to match _control and test_ nodes/attributes with each other for comparison. If an control/test attribute or node is not match during the matching phase, it is marked as either _missing_ or _unexpected_, depending on whether it is a control or test attribute/node.

Matchers are little more involved to create than filters and comparers. They are generally implemented as iterators using the `yield return` keyword to return matches.

The general behaviour for _generalized_ matchers is to attempt to match all unmatched _control_ nodes/attributes with a _test_ node/attribute, but not match it again if it has already been matched before. The simplest example of this is the built-in `AttributeNameMatcher`, that, as the name suggests, matches attributes of two previously matched elements, by their name: 

```csharp
public static IEnumerable<AttributeComparison> Match(IDiffContext context, SourceMap controlSources, SourceMap testSources)
{
    if (controlSources is null) throw new ArgumentNullException(nameof(controlSources));
    if (testSources is null) throw new ArgumentNullException(nameof(testSources));
    
    // Note the call to "GetUnmatched()". It returns any source that have not been previously matched.
    foreach (AttributeComparisonSource control in controlSources.GetUnmatched())
    {
        // In this step the testSources map is query for the existence of an attribute
        // with the same name that is NOT previously matched. 
        if (testSources.Contains(control.Attribute.Name) && testSources.IsUnmatched(control.Attribute.Name))
            yield return new AttributeComparison(control, testSources[control.Attribute.Name]);
    }

    yield break;
}
```

The forward searching node matcher is a lot more complex. It only matches nodes that are of the same type, by trying to match nodes at the same index. If a match is found it is returned, otherwise it tries the node at index + 1, until it reaches the end of the node list and gives up.

```csharp
public static IEnumerable<Comparison> Match(IDiffContext context,
                                        SourceCollection controlSources,
                                        SourceCollection testSources)
{
    if (controlSources is null) throw new ArgumentNullException(nameof(controlSources));
    if (testSources is null) throw new ArgumentNullException(nameof(testSources));

    // NOTE again the use of GetUnmatched. This makes sure that previously matched nodes are skipped.
    var lastMatchedTestNodeIndex = -1;
    foreach (ComparisonSource control in controlSources.GetUnmatched())
    {
        // The helper method listed below searched the testSources from the last matched index 
        // to see if a match can be made.
        var comparison = TryFindMatchingNodes(control, testSources, lastMatchedTestNodeIndex + 1);
        if (comparison.HasValue)
        {
            // If a match is made, it is returned and the last matched index is updated.
            yield return comparison.Value;
            lastMatchedTestNodeIndex = comparison.Value.Test.Index;
        }
    }

    yield break;
}

private static Comparison? TryFindMatchingNodes(in ComparisonSource control, SourceCollection testSources, int startIndex)
{
    // The GetUnmatched methods takes an optional parameter, startIndex,
    // which skips over the unmatched nodes with an index less than start index.
    foreach (ComparisonSource test in testSources.GetUnmatched(startIndex))
    {
        // The check uses the IsSameTypeAs extension method on 
        // the INode type to compare the control node with the test node.
        if (control.Node.IsSameTypeAs(test.Node))
        {
            return new Comparison(control, test);
        }
    }
    return null;
}
```

A _specialized_ matcher, like the [CSS selector element matcher](https://github.com/AngleSharp/AngleSharp.Diffing/blob/master/src/AngleSharp.Diffing/Strategies/ElementStrategies/CssSelectorElementMatcher.cs), will run before the generalized matchers, and check if for elements with the `diff:match` attribute. If one is found, it will use the value in the attribute to query the _test sources DOM tree_ for a matching element, and return that match.

## Creating comparer strategies
A compare strategy is used to evaluation a matched set of nodes or attributes and decide if the are semantically the same or different.

## Creating strategy libraries/collections
If you are creating a set of strategies and want to make it easy for users to use them during a diffing operation, e.g. via the `DiffBuilder` type, it is recommended to include an extension method with your library, that handles the registration correctly (e.g. is it a specialized or general strategy).

For example, this extension method adds the standard attribute comparison logic and ensures that all the needed strategies are added in the correct order with the right category:

```csharp
public static class DiffingStrategyCollectionExtensions
{
    public static IDiffingStrategyCollection AddAttributeComparer(this IDiffingStrategyCollection builder)
    {
        builder.AddMatcher(PostfixedAttributeMatcher.Match, StrategyType.Specialized);
        builder.AddComparer(AttributeComparer.Compare, StrategyType.Generalized);
        builder.AddComparer(IgnoreAttributeComparer.Compare, StrategyType.Specialized);
        return builder;
    }
}
```