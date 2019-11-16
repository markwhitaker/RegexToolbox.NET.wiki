## Contents

 - [Overview](#overview)
 - [Attaching a logger](#attaching-a-logger)
 - [Example](#example)
 - [Specifying a custom prefix](#specifying-a-custom-prefix)

## Overview

If you'd like to take a peep under the hood and see how your regex is being built, step by step, you can attach a logger to `RegexBuilder`.

## Attaching a logger

`RegexBuilder` is completely logger-agnostic: it doesn't log to any particular logging output or framework, it just allows you to attach a logger of your choice.

There are two ways to do this:

1. `AddLogger(ILogger logger)`: provide your own implementation of `RegexBuilder.ILogger`
2. `AddLogger(Action<string> logFunction)`: pass a lambda that takes a `string` parameter

Whichever you use, just call `AddLogger()` at the top of your `RegexBuilder` pipeline to get log output as shown below.

## Example

Using the lambda version of `AddLogger()` like this:

```c#
var regex = new RegexBuilder()
    .AddLogger(Console.WriteLine)
    .WordBoundary()
    .Text("Regex")
    .AnyOf("Builder", "Toolbox")
    .WordBoundary()
    .BuildRegex();
```

will output this to your console:

```text
RegexBuilder: WordBoundary(): \b
RegexBuilder: Text("Regex"): Regex
RegexBuilder: AnyOf("Builder", "Toolbox"): (?:Builder|Toolbox)
RegexBuilder: WordBoundary(): \b
RegexBuilder: BuildRegex(): \bRegex(?:Builder|Toolbox)\b
```

**Note:** logging only starts at the point where you call `AddLogger()`, so you'll probably want to call it right after the constructor.

## Specifying a custom prefix

If you'd prefer a different prefix instead of `RegexBuilder` you can specify that as an extra argument to either version of `AddLogger()`:

```c#
var regex = new RegexBuilder()
    .AddLogger(Console.WriteLine, "My sample regex")
    .WordBoundary()
    .Text("Regex")
    .AnyOf("Builder", "Toolbox")
    .WordBoundary()
    .BuildRegex();
```

will output this:

```text
My sample regex: WordBoundary(): \b
My sample regex: Text("Regex"): Regex
My sample regex: AnyOf("Builder", "Toolbox"): (?:Builder|Toolbox)
My sample regex: WordBoundary(): \b
My sample regex: BuildRegex(): \bRegex(?:Builder|Toolbox)\b
```