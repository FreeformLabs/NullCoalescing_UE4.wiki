# Null Coalescing Assignment Operator

**The Null Coalescing Assignment Operator initializes the first operand with the second unless it is already non-null, then returns the value of the first operand.**

In other terms, instead of explicitly testing for null and wiring up a set like this:

![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/manual%20null%20coalescing%20assignment%20return.webp)

You can use Null Coalescing Assignment instead:

![](https://raw.githubusercontent.com/FreeformLabs/NullCoalescing_UE4/main/null%20coalescing%20assignment%20return.webp)

This gives you a wonderfully concise and performant way of implementing [lazy initialization](https://en.wikipedia.org/wiki/Lazy_initialization) in Blueprints!  The same [additional advantages described for pure Null Coalescing](#null-coalescing-operator) apply here, too.