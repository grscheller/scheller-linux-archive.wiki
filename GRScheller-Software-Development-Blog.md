![Bethlehem Steel](http://lehigh.happeningmag.com/wp-content/uploads/2013/07/Bethlehem-Steel.jpg)

## Scala Implicits \[2017-08-01\]:
There's seems to be a big hole in my Scala toolbox - Implicits.
I like to make everything explicit.  I like code that you can reverse
engineer easily.  I don't like hunting all over a code base to figure
out the context in which a piece of code is executing.  For that 
reason, I have tended not to use Scala implicit parameters and conversions.

After viewing [Martin Odersky's keynote talk](https://www.youtube.com/watch?v=Oij5V7LQJsA&t=190s) at
Scala Days Chicago 2017, I realize that he has many of the same concerns.  I need to
try to understand implicit parameters/conversions because that is an important direction
the language is taking.  One good argument he makes is that the Reader Monad is "too powerful"
for just the purpose of defining a context.  Implicit techniques are not only much simpler,
they come with a substantially less computational price.  Supplying context should not require sequencing.

## My evolution so far as a FP Scala Developer \[2017-07-02\]:
1. Using scala as a better java
2. Mix of OOP + FP elements - avoiding vars and nulls
3. Type level annotation - to get OOP and FP to play nice together
4. Use objects as name spaces; replace inheritance with traits & case classes
5. Majority FP - using monads, functional error-handling, composition
6. Pure FP where only inner most and outer most edges of code is imperative
7. Type level programming using type classes and type level features
8. Category theory based programming using scalaz/cats libraries

Currently, I am somewhere between steps 6 and 7.  I might go back and try Haskell
again to help me tackle step 8.

## My Scala programmer background \[2017-07-02\]:
I don't come from a Java OOP background.  Python run-time OOP allowed me to finally
understand C++ style compile-time OOP.  Professionally I have been able to apply these OOP skills to write
very OOP MATLAB GUI programs, but my experience has been primarily in imperative non-OOP scientific applications programmer for the Department of Defense.

I am a Linux based developer having learned System V Unix while at Bell Laboratories in the late 80's.
I gave up on Windows based development after reverse engineering enough of Microsoft Visual C++ 4.0
Foundation Class Libraries to be disgusted with it.

For some reason one day, I decided to teach myself Lisp.  This is something I totally failed at while a
physics undergraduate in the early 1980's.  I wished to see if my increased level of programming maturity
would allow me to learn it.  This led be to Racket(PLT Scheme) and eventually playing with Haskell.
I have struggled with Haskell and I am not yet beyond a beginner level.  Despite a master's degree
in mathematics, I found understanding its Category Theory aspects difficult.  I tried using the book
[Real World Haskell](http://book.realworldhaskell.org/) by Bryan O'Sullivan, Don Stewart, and John Goerzen
but was not ready for it.
[Learn You a Haskell for Great Good!](http://learnyouahaskell.com/) by Miran Lipovaca was much more
helpful to me.

After reading some of the Functional Programming academic papers, I decided I needed a good FP tutorial.
For the past year or so, I have been working my way through the book 
[Functional Programming
in Scala](https://www.manning.com/books/functional-programming-in-scala) by 
Paul Chiusano and Runar Bjarnason.  This led me to the Scala Programming Language.  You can follow my progress working through this book
[here](https://github.com/grscheller/scheller-linux-archive/tree/master/fpinscala).

At this point, I am best described as a functional programming enthusiast/hobbyist. 
