Totally up for discussion

* Transpiles to python or javascript 
* Optionally typed
* Strong typing
* [Method Cascades](http://en.wikipedia.org/wiki/Method_cascading)
* Keywords (`begin` or `<control flow keyword>` for beginning, `end` for end) for scope separation
* Lexical (static) scoping
* Expressive compiler - catch errors at compile time. 
* No warnings
* [String interpolation](http://en.wikipedia.org/wiki/String_interpolation)
* String formatting
* [Parallel and chained assignment](http://en.wikipedia.org/wiki/Assignment_(computer_science)#Chained_Assignment)
* [Operator overloading](http://en.wikipedia.org/wiki/Operator_overloading)
  * Reverse polish notation?
* Comprehensions/generators - lazy generated, if possible
* TIMES FOR TOAL
* First class functions
* Generics (if we end up doing object oriented)
* Template strings (Probably unnecessary with string interpolation). 
* Tuples
* Anonymous functions
* Sane error handling, especially for async code - Up for discussion. Ideas:
  * I like how dart does it by having [error handling in futures](https://www.dartlang.org/articles/futures-and-error-handling/). Essentially there's a separate callback that gets called if an exception gets thrown. 
  * I've heard good things about how [Go supports error handling](http://blog.golang.org/error-handling-and-go). I'm not quite sure how that works with async code. 
* Infinite lists (lazy generated, of course). 
* has significant newlines -- handle logical lines in a similar way as python (can escape logical newline)
* Syntactic sugar for asynchronous code - see [futures/promises](http://en.wikipedia.org/wiki/Futures_and_promises). 
* Explicit statement to alter global variables (like Python or Ruby) ? 
* Don't allow for redeclaration ?
* Have precedence/associativity/defined order like Java? pro: no ambiguity in when operands are evaluated; con: less compiler flexibility for multi-core processing
  * Alex note: I seriously doubt we'll get to a point next semester where we'll be worried about muti-core processing. I do like the idea of less ambiguity - that's one of my goal for this language. 
* lazy evaluation? pro: infinite lists; con: expensive/complicated to delay evaluation
* TIMES FOR TOAL
  * Syntax idea:
```
do 5*:
   <code>
end
```
* For loop syntax: I like how bash/ada does it: `for 0..10:`, or if we want a step that's not "1": `for 0..10..2:`. 
  * Also, support for a function/lambda to calculate the next number in the iteration - `for 0..10..x => x^2:`
* loop through a collection without concern of the index
  * Also, key/value looping for hashmaps. 
  * Enumerate (similar to python) to get index if you want when looping
* Sane way of reading from stdin/files
* Loop control flow:
  * Can we change the loop variable?
    * Alex: I vote no
  * Breaks?
    * Alex: I vote yes, but I'm willing to be convinced otherwise.
* Numbers:
  * Arbitrary precision decimals
  * Automatic conversion between short/int/long/BigNum
* Iterators:
  * Implicit - use sequences like python
* Collections built in by default.
  * Lists (we're calling them lists dang it! How else will we get extra points from Toal?)
  * Sets/Multisets
  * Stacks
  * Maps/Ordered Maps/Multimaps
  * Deque/Priority Deque
  * Tree
  * n dimensional list (If we can easily do this with Lists, that'd be cool, otherwise separate data type).

