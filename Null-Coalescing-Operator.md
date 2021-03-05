# Null Coalescing Operator

**The Null Coalescing Operator returns the first of its given inputs that is not null.**

In other terms, instead of explicitly testing for null and wiring up two returns like this:

![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/manual%20null%20coalescing%20return.webp)

You can use Null Coalescing instead:

![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/null%20coalescing%20return.webp)

The difference is even more dramatic when it comes to logic that you would prefer to have in-line in your event graph:

![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/null%20coalescing%20in%20event%20graph.webp) vs ![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/manual%20null%20coalescing%20in%20event%20graph.webp)

Careful you don't accidentally change a parameter on one node and not the other!  While you could clean this up by collapsing the coalescing logic into a function...

![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/manual%20coalescing%20function.webp) ![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/coalescing%20function%20use.webp)

... this isn't an equivalent solution: the indirection caused by calling a function causes the addition of extra jump & copy instructions into the compiled blueprint bytecode, which has a negative impact on performance.