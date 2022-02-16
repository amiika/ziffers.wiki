# Generative syntax

Generative syntax is a way of defining aleatory melodies (which is a fancy word for random or semirandom melodies). **?** is a random note, **(x,y)** is a random note between x and y, **[a,b c,d]*** will randomnly pick one from the list, for example:

```
z1 "[: q ? ? ? 0 ? ? ? (1,2) [6,7] (1,2) [6,7] (1,2) [6,7] (1,2) [6,[7 2,8,9 3,11]] :]"
```

Random syntax can also be recursive which will eventually melt your brain:

```
z1 "([1,4,5,3],[(6,7),(6,[8,10,11]),(6,[9,10,39])])" # This is a loop of a single note
```

As you might have noticed, everything can be recursive, meaning that you can put random numbers inside your random numbers (yo dawg) and create pretty crazy ass combinations:

```
zplay "(1,(2,[4,5,(6,9),10]))" # Plays a random note 1 between 2 between 4 or 5 or 6 between 9 ... and so on.
```

To repeat the process again (like the teletubbies would want) you can use repeated sets like so:

```
zplay "{: (1,(2,[4,5,(6,9),10])) :4}"
```

Sets are also pretty nifty for doing all sorts of things, for example:

```
z1 "q {0 1 2 3}+(1,3)" # Adding random stuff to set

zplay "q {0 1 2 3}*{-1 1 -1 1}" # Cartesian product

z1 "q {1 2 3 4}+[1 3, 2 2, 3 1]" # Cartesian sum with a random set

zplay "{1 2 3}<>{4 5 3}" # Zip to sets
```

See **Sets** for more info.

## Random note

Use **?** for random number between 0-11

```
z1 "q 0 ? 1 ? 2 ? 3 ?"
```

## Random between x and y

There is 3 different ways of using random numbers. Syntax **(x,y)** creates random number between x and y. Random numbers can also be used to create a set of integers splitted from the random number **(x;y)** or chords **(x:y)**.

```
zplay "(1,5)" # Random number between 1 and 5

zplay "{: (1,4) :4}" # Random number between 1 and 4 - 4 times

zplay "(1000;5000)" # Generates a set: 1 2 4 3

zplay "(1000:5000)" # Generates a chord: 1243

zplay "(1,30) (1;30) (1:30)" # Generates: =23 2 3 14"

zplay "((10,50):(100,1000))" # Generates random chord between random numbers

zplay "((10,50);(100,1000))" # Generates random set from random numbers

zplay "([2,4,6],[7,8,12])" # Generates random number between numbers picked from a spesific set of numbers
```

## Random decimal

Random decimals can be used to define random note lengths or parameter values:

```
# Random note length between 0.1 and 0.25
z1 "(0.1,0.25) 1"
# Set release to random between 0.1-2.0 and note length between 0.1-1.0
z2 "R<(0.1,2.0)> (0.1,1.0) 0..3"
# Random slide length
z3 "q ~<(0.01,1.0)>0123"
```

## Sequences / Pitch sets
Create sequences of pitches using **s..e** notation. Alternatively sequences can also be parsed as splitted integers **s;;e** or chords **s::e**.
```
zplay "1..7" # Sequence: 1 2 3 4 5 6 7

zplay "q 0..(1,7)" # Random sequence from 0 to random

zplay "10..12" # Sequence: =10 =11 =12

zplay "10::12" # Sequence: 10 11 12

zplay "10;;12" # Sequence: 1 0 1 1 1 2
```

**Arithmetic sequences**
```
zplay "0..6+2" # Sequence: 0 2 4 6

zplay "0..6+4" # Sequence: 0 4

zplay "0..6*4 # Sequence: 0 4 8 12 16 20

zplay "0..4**2" # Geometric sequence: 1 2 4 8

zplay "-3..4*3" # Sequence: -3 0 3 6

zplay "q 100::200+8" # Sequence of chords: 100 108 116 124 132 140 148 156 164 172 180 188 196

# Random arithmetic sequences
z1 "a {0..3*(1,7)} h {(0,2)..2*(1,9)} a {0..3*(-7,-5)}", synth: :piano, key: :c4, scale: :minor

# Real fun starts when the generated sequences are summed together as sets (sometimes called Slonimsky sets).
zplay "q {0..4*3}+{2..-5*2}"
```

Sequences, random numbers and random picks can with set syntax **{ }** to randomize or transform the set:

**? = Randomize / take random n**

```
zplay "{1..7}~" # Sequence in random order: "2135764"

zplay "{1..7}~3" # Sequence from 1 to 7 take random 3: "152"

zplay "{1..9+2}?3" # Can be combined with take random

zplay "{1 3 4 6 7}~2" # Take different random 2: "3 6"

zplay "{1 3 4 6 7}?2" # Take random 2: "3 3"

z1 " {: (1,4)..[5,6,7] :3}~<qeeq>" # Create random range between randomized values and add note lengths
```

# Sets

Ziffers sets are ordered sequences of pitch classes denoted using **{ }** characters. Sets can be created, modified and combined with other sets using operators.

# Operators

Set operations include all basic computational operators including *, +, -, **,  /, ^, %, |, &, <<, >>. See [ruby's operators](https://www.tutorialspoint.com/ruby/ruby_operators.htm for more details.

Examples:

  ```
  zplay "{0 1 2 3}+3" # Add 3 to each in a set

  zplay "{0 1 2 3}+(1,6)" # Add a random number to each in a set

  zplay "{0 1 2 3}<<(0,3)" # Add a random number to each in a set

  zplay "{0 1 2 3}<<(1,3)" # Do a binary left switch using random number

  zplay "{1 2 3}+{2 4 6}" # Do cartesian sum with two sets

  zplay "{{1 2 3}*{2 4 6}}%7" # Do cartesian product with two sets and use mod 7

  ```

Additionally there are support for different array operations, such as:
 **<>** [zip](https://ruby-doc.org/core-3.0.2/Array.html#method-i-zip)
 **<*>** [pitch multiplication](https://en.wikipedia.org/wiki/Multiplication_(music))
 **<+>** [product](https://ruby-doc.org/core-3.0.2/Array.html#method-i-product)
 **<&>** [intersection](https://ruby-doc.org/core-3.0.2/Array.html#method-i-intersection)
 **<|>** [union](https://ruby-doc.org/core-3.0.2/Array.html#method-i-union)
 **<->** [difference](https://ruby-doc.org/core-3.0.2/Array.html#method-i-difference)

Examples:

```
zplay "{1 2 3}<>{3 6 3}" # Zip to sets
zplay "{1 2 3}<+>{3 6 3}" # Product of two sets
zplay "{1 2 3}<*>{3 6 3}" # Two sets interval multiplication
zplay "{1 2 3}<&>{3 6 3}" # Intersection of two sets
zplay "{1 2 3}<|>{3 6 3}" # Union of two sets
zplay "{1 2 3}<->{3 6 3}" # Difference of two sets
```

# Sets and set theory

As you might have already noticed Ziffer's sets are not really sets in a strict set theory sense. If you really want to create a set (meaning no same pitch classes), you can use different set operators.

Note lengths can be used with the traditional set operations, but two pitch classes with different length are considered as equal, for example:

```
zplay "{1 2 q3}<|>{2 6 e3}" # Union of two sets with note lengths
```

To change the behaviour use **Ziffers.set_eql_keys** method to define which keys are compared, for example:

```
Ziffers.set_eql_keys([:pc,:sleep]) # Currently only global definition possible

zplay "{1 2 q3}<|>{2 6 e3}" # Union of two sets with different result
```

Alternative you can use **to_pc_set** method to get rid of extra notes from the set:

```
not_a_set = zparse "q {0 1 2 3 0 1 2 3}*{1 3 2}", scale: :chromatic
pc_set = not_a_set.to_pc_set # Transform to pitch class set
zplay pc_set
```

## Set note lengths

**<qee> = note lengths**
```
zplay "{1..4}<qe>" # With note lengths: "q2e2q3e4"

zplay "{1 2 3 4 5}<qe>" # With note lengths: "q1e2q3e4q5"

zplay "{1..9+2}+1*2<qeq>" # Note lengths can be combined with any operations in a set
```

## Set looping

**{: :} = do n-times**
```
zplay "{: 1..3 :}" # Create sequence 2 times

zplay "{: 1..3 (4,6) :3}~ # Create sequence add random number and randomize order 3 times

```

## Polynomial functions

Set's can be transformed using polynomial functions. Each term of the polynomial function is added at the end of the set, for example: {n..n}(2x^2)(x+2)

Examples:
```
zplay "q {0 1 2}(2x-1)" # Polynomial with one term
zplay "q {0 1 2}((2x-1)(2x^2-4))" # Polynomial with two terms
zplay "q {0 1 2}((2x)-(3x))" # Polynomial sets substracted
z1 "q {0 1 2}(((1,2)x-1)(x-[4,1,-1]))" # Random polynomial functions
z1 "q { (1,4) }((2x-1)+(2x-(4,6))+(x-(1,4)))" # Multiple additive polynomial functions
zplay "{0..10}(x-(1,7))" # Random polynomial function applied to range
```

## Conditional functions

Set's can also be transformed conditionally using alternating functions

Examples:
```
zplay "{(1,5)}(x<2?4)"
zplay "{: (1,6) :5}(x>3?x+10)"
zplay "{0..20}(x>7?x-(1,7):x+2)"
zplay "{0..10}(x>3?x-(1,4):x+(1,4))"
```

## Set transformations

There are some quick and simple transformations that can be done with set notation in addition to **Transformations** you can do after the notation is parsed.

```
zplay "{0 1 1 2}!" # ! Unique set: 0 1 2
z1 "{1 2 3 4}@" # @ Reflect set. Nice for loops
z1 "q {{-3..4}((3x+2)(3x^3))}$" # $ Splits generated integers 1432 -> 1 4 3 2
z1 "q {{-3..4}((3x+2)(3x^3))}&" # $ Splits generated integers 1432 -> 1 4 3 2
z1 "q {{-3..4}((3x+2)(3x^3))}$!" # Unique set and reflect can be combined with other transforms
```

## Variable assignation

Ziffers notation can be assigned to a variable using <{variable_name}={ziffers}> notation. This allows you to assign larger piece in single character and create patterns using those variables.

Variables can also be assigned with a chance using <{chance}%{variable_name}={ziffers}!={ziffers}> notation.

Examples:
```
zplay "<a=1234><b=321>abab"

zplay "<a=(1..3)%s><b=(-2..1)%s>aabb"

zplay "q<0.5%a=1><0.5%b=3><0.5%c=3>abc" # 50% chance to appear

zplay "<0.5%p=q1234!=q4321>p" # 50% chance to be q1234 or q4321
```

# Post note

Ok ... thats it. Now go crazy with the combinations ...

Maybe something minorly disturbing:

```
z1 "q {{1..4*(2,5)}%6*{1 -2 -1 (-1,2) -2 3}}<qee>", scale: :minor
z2 "{036 468}*[1,-2,3,4]", scale: :minor
```

Or some atonal mayhem:
```
z1 "{{{(1,10)..(15,25)}~*{[2 3 1, -1 2 3, 5 3 2]}}%24}<qee>", scale: :chromatic
z2 "q {0 31 2 46}*{2 [-1,-2,3] (3,4) (1,4)}", scale: :chromatic
```

This generative syntax / live code golfing thing is still evolving so leave feedback or post issues if you run into some problems.
