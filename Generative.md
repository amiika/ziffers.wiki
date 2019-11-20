# Randomization and generation

Generative syntax is a way of defining random or semirandom melodies, for example:

```
zplay " |: ???0???q(1,2)[6,7](1,2)[6,7] (1,2)[6,7](1,2)[6,7] :| ", groups: false
```

Try is out and leave your thoughts! At least check it out later as this syntax is just very first attempt to create such notation :)

## Random note

Use **?** for random degree between 1-7

## Random between
```
zplay "(1,5)" # Random numer between 1 and 5

zplay "(1,7)" # Same as ?

zplay "(1,4)*4" # Random numbers between 1 and 4: "2341"

zplay "(3000,4000)^qeee*4"  # Create 4 random numbers between 3000 and 4000: "q3e532"
```

## Sequences / Pitch sets
Create sequences of pitches using (..1234) or (1..4) notation:
```
zplay "(..13425)" # Just the sequence: 13425

zplay "(1..7)" # Sequence from 1 to 7: "1234567"
```

Sequences can be manipulated using following commands:

**? = Randomize / take random n**

```
zplay "(1..7)?" # Sequence in random order: "2135764"

zplay "(1..7)?3" # Sequence from 1 to 7 take random 3: "152"

zplay "(13467)?2" # Take random 2: "36"
```

**+ = Step**
```
zplay "(1..9)+2" # Sequence from 1 to 9 using step 2: "13579"

zplay "(1..9)+2?3" # Can be combined with take random
```


**% = mirroring**
```
zplay "(1..3)%m" # Mirroring: "123321"

zplay "(1..3)%r" # Reversing: "12321"

zplay "(1..3)%s" # Reversing skipping the last: "1232"
```

**^ = note lengths**
```
zplay "(1..4)^qe" # With note lengths: "q2e2q3e4"

zplay "(..12345)^qe" # With note lengths: "q1e2q3e4q5"

zplay "(1..9)+2?3%m^qeq" # Can be combined with step, take random and mirroring
```

**\* = do n-times**
```
zplay "(1..3)%s*2" # Reversing sequence two times: "12321232"  

zplay "(1..3)?*3" # Create 1..3 in random order 3 times

zplay "(1..7)+2?%r^eqe*3" # Go crazy with the combinations.
```

**NB!**

Combinations are always processed in following order: + ? % ^ \*

Sequences can also be useful with arpeggios, see **arpeggios_example.rb**.

## Choose random from array

Use [q1,e2345,h3] for randomly selected lengths and degree/degrees from the array.
```
zplay "[1,4,6,7]*4" # Choose from array 4 times

zplay "[(1,3),(1..5,2)]" # It is also possible to combine any other ziffers syntax inside the choose array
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
