# Fractal melodies

Ziffers can be used to generate fractal melodies using L-system based approach. Define transformation **rules** as hash object and use **gen** parameter to define amount of generations the rules are run against.

Matched values are defined as hash keys and replacements as hash value. For example:
```
zplay "1", rules: {"1"=>"13","3"=>"6431"}, gen: 3
```

Key can be string or regular expression that represents the string to be matched and replaced. You can feed back the matched string with $ or ${1-9} if using regexp groups. Use single quotes to evaluate the calculations:

```
zplay "1", rules: {/(3)1/=>"q'$1+1'1'$1+2'",/[1-7]/=>"e313"}, gen: 4
sleep 2
zplay "123", rules: {/[1-9]/=>"'$*1' [e,q] '$*2'"}, gen: 4
```

## Stochastic rules

Stochastic rules can be written using the ziffers **random syntax** or **variable syntax** to define different chance of replacement. This way you can vary the replaced matches when using alternative random seeds:
```

zplay "q1234", rules: {"1"=>"<0.2%a=(1..9)?6!=1>a"}, gen: 9
zplay "q1234", rules: {/[1-7]/=>"<0.2%a=(1..7)?!=$>a"}, gen: 3
```

## Context dependent rules

Use regular expression lookbehind and lookahead syntax. For example this would match 3 only if it is between 1 and 2:
/(?<=1)3(?=2)/

## Generation specific rules

Use Array or Ring to indicate which generation the rules will affect, for example:

Rules for first and third generations only:
```
zplay "1234", rules: {"3"=>["73",nil,"94"]}, gen: 6
```

Rules for every third generation:
```
zplay "1234", rules: {"3"=>(ring nil, nil,"123")}, gen: 6
```

## Markov chains and automata rules

Markov chains can also be created using the **rules** that will produce next set of notes in a way that the end result does not grow. This type of rule somewhat similar to cellular automata.

This type of rules can be played in a loop, for example:
```
z1 "q1", seed: 1, rules: {
  "1"=>"2",
  "2"=>"3",
  "3"=>"[1,2]"
}
```

Note that use of **seed** is mandatory with this type of rules in a loop. Alternatively you can define **gen**, but the loop then plays only that given generation.

Notice that editing the rules and running the code again wont start automatically from the first generation. Use **reset** to if you want to start from the beginning when running the code.

Example with reset:
```
use_synth :chipbass

z1 "q12e3456", reset: true, seed: 3, rules: {
  "1"=>"[2,4]",
  "2"=>"[1,5]",
  "3"=>"5",
  "4"=>"3",
  "5"=>"[1,3]"
}
```

Same thing can also be done using **lsystem** and live_loop:
```
use_synth :chipbass

n = lsystem("12e3456",{"1"=>"[2,4]","2"=>"[1,5]","3"=>"5","4"=>"3","5"=>"[1,3]"},10).ring

live_loop :p do
  sample :bd_tek
  zplay n.tick
end
```
