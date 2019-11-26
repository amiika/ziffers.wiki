# Number notation

Ziffers is a string based musical notation where each number or character has individual meaning on its own. Melodies are written using numbers 0-9 or characters 'T' 'E' which can be used in chromatic scale (T=10, E=11).

By default melodies are played in C Major. Examples:

```
# Play 0 1 2 3 sequentially, in key of C its C D E F:
zplay "0 1 2 3"

# Play 0 and then chord 023:
zplay "0 023"

# Play the chromatic scale:
zplay "0 1 2 3 4 5 6 7 8 9 T E", scale: :chromatic

# Play in D Minor:
zplay "0 023 3 468", key: :d, scale: :minor
```

# Note lengths

Default note length is a whole note **w**, meaning 1 beat of sleep after the note is played. Note lengths can be changed with characters, list notation or Z notation.

Most common note length are:

- **w** = Whole (Semibreve)
- **h** = Half (Minim)
- **q** = Quarter (Crotchet)
- **e** = Eight (Quaver)
- **s** = Sixteenth (Semiquaver)

Note length definition is always sticky, meaning you only have to type note length once when you need to change the length of the following melody. For example note lengths in Blue bird song can be defined using characters **w** and **q** for Whole and Quarter notes:

```
zplay "|q 4 2 4 2 | 4 5 4 2 | 3 1 3 1 | 3 4 3 1 | 4 2 4 2 | 4 5 4 2 | w4 | q4 3 2 1 | w0 |"
```

## List of all note length characters
- **m** = Max = 15360 ticks = 8 beat
- **k** = Max triplet = 10240 ticks = 5,333 beat
- **l** = Long = 7680 ticks = 4 beats
- **p** = Long triplet = 5120 ticks = 2,666 beat
- **d** = Double whole = 3840 ticks = 2 beat
- **c** = Double whole triplet = 2560 ticks = 1,333 beat
- **w** = Whole = 1920 ticks = 1 beat
- **y** = Whole triplet = 1280 = 0,666 beat
- **h** = Half = 960 ticks = 0.5 beat
- **n** = Half triplet = 640 ticks = 0.333 beats
- **q** = Quarter = 480 ticks = 0.25 beat
- **a** = Quarter triplet = 320 ticks = 0,1666 beat
- **e** = Eighth = 240 ticks = 0.125 beat
- **f** = Eight triplet = 160 ticks = 0,08333 beat
- **s** = Sixteenth = 120 ticks = 0.0625 beat
- **x** = Sixteenth triplet = 80 ticks = 0,041666 beat
- **t** = Thirty-second = 60 ticks = 0.03125 beat
- **g** = Thirty-second triplet = 40 ticks = 0,0208333 beat
- **u** = Sixty-fourth = 30 ticks = 0.015625 beat
- **j** = Sixty-fourth triplet = 20 ticks = 0,01041666 beat
- **z** = Zero = 0 ticks = 0 beat

Note that **i**, **v** (chords), **r** (rest) and **b** (flat) are exceptions to a rule that all lower letters are note lengths!

## Ties

Ties can be created using multiple note length characters. Tied note lengths are summed up for the next degree, for example:

```
# q+e=0.375
zplay "q 0 qe 2 3 4 qe 3 4"
```

## Dotted notes

**.** for dotted notes. First dot increases the duration of the basic note by half of its original value. Second dot half of the half, third dot half of the half of the half ... and so on. For example dots added to Whole note "w." will change the duration to 1.5, second dot "w.." to 1.75, third dot to 1.875.

## List notation

```
zplay "(4 2 4 2) (4 5 4 2) (3 1 3 1) (3 4 3 1) (4 2 4 2) (4 5 4 2) 4 (4 3 2 1) 0"
```

List notation divides the previous note length to equal proportions and can be used to create complex patterns:
```
zplay "w (1 2 3 4) h (1 2 3 4) q (1 2 3 4) w (1 2(3 4)) h ( 1 ( 2 ( 3 ( 4 ))))"
```

## Triplets

Triplets can be defined using note characters or by list notation, for example:

```
# Triplets with note characters
zplay "q 2 6 a 1 3 2 q 5 1 a 4 3 2"

# Triplets with list notation
zplay "q 2 6 h (1 3 2) q 5 1 h (4 3 2)"
```

## Z escape notation

Z escape notation can be used to define the note length manually using beats or ticks.

Floats and integers smaller than 20 are interpreted as beats:
```
zplay "Z0.25 4 2 4 2 | 4 5 4 2 | 3 1 3 1 | 3 4 3 1 | 4 2 4 2 | 4 5 4 2 | Z1 4 |Z0.25 4 3 2 1 | Z30.0 0"
```

Integers bigger than 20 are interpreted as ticks (tick / 1920):
```
zplay "Z480 4 2 4 2 | 4 5 4 2 | 3 1 3 1 | 3 4 3 1 | 4 2 4 2 | 4 5 4 2 | Z1920 4 | Z480 4 3 2 1 Z1920 0"
```

## Parameters

Default note length can also be changed via parameter, for example:
```
# Plays short e f g notes for 1 note per beat.
zplay "1 2 3", release:0.25, sleep: 0.25
```

# Rest or silence

Use **r** to create musical rest in the melodies. r can be combined with note length, meaning it will sleep the length of the r, for example:

```
# Play quarter note 1 (D) and then sleep half note and then play half note 2 (E)
zplay "q 1 h r 2", key: :d
```

# Sharp and flat

- **\b** is flat
- **\#** is sharp

Sharps and flats are not sticky so you have to use it every time before the note number. For example in key of C: \#0 = C#

# Octave change ^ _

To create higher notes during the melody you can use ^ which makes the note go one octave higher, for example ^0 is same as 7 in the major scale.

Use _ to change the octave one step lower.

Octave change is sticky, meaning after _ you have to use ^ to come back to the original octave, for example:  

```
zplay "|: q0 1 2 0 :|: q2 3 h4 :|: e4 5 4 3 q2 0 :|: q0 _4 ^h0 :|", key: :e, scale: :major
```

# Negative degrees

Using negative degrees is other way to play lower notes. Consider a scale as number line from negative to positive:

```
zplay "-9 -8 -7 -6 -5 -4 -3 -2 -1 0 1 2 3 4 5 6 7 8 9"
```

In most cases it is more intuitive to use -3 than \_4, for example:

```
zplay "|: q0 1 2 0 :|: q2 3 h4 :|: e4 5 4 3 q2 0 :|: q0 -3 h0 :|", key: :e, scale: :major
```

# Escaping degrees using =

In some cases it might be easier to escape the digits that require more characters than one. To do this you can use the **=** character.

**=** character evaluates the characters between the **=** and the next empty space:

```
zplay "=-10 =12 =24"
zplay "=1*1 =2*2 =3*3 =4*4"
```

You can also use [ruby string interpolation](https://en.wikibooks.org/wiki/Ruby_Programming/Syntax/Literals#Interpolation) in combination with the **=** character:

```
# Plays degrees [0, 0, 2, 3, 4, 6, 6, 9, 8, 12, 10, 15, 12, 18, 14, 21, 16, 24, 18, 27]
10.times do |n|
  zplay "=#{n*2} =#{n*3} "
end
```

## Bars

**|** Bars are just nice

# Repeats

## : Basic repeat

Use **:** as basic repeat, for example in Frere Jacques:

```
# Repeat every bar
zplay "|: q0 1 2 0 :|: q2 3 h4 :|: e4 5 4 3 q2 0 :|: q0 _4 ^h0 :|", key: :e, scale: :major
```

## Alternative sections or numbered endings

Use **;** in repeats for alternative sections, like "|: 123 ; 432 ; 543 :|".

Alternative endings in ievan polkka:

```
zplay "|:q0 e0 0 q0 1| q2 0 0 2 |;q1 _6 6 ^1 |q2 0 h0 ; q. 4 e3 q2 1|q2 0 h0:|"\
  "|:q4 e4 4 q3 2|q1 _6 6 ^1|;q3 e3 3 q2 1|q2 0 0 2;q3 e3 3 q2 1|q2 0 h0:|", key: :g, scale: :minor
```

## D.S repeat

Use **@ ... @** to repeat multiple sections. For example this play row row row your boat 2 times and then the last section 2 times at the end:

```
zplay "|:q .0 .0|q0 e1 q.2|2 e1 q2 e3|h.4|e7 7 7 4 4 4 2 2 2 0 0 0|q4 e3 q2 e1|h.0:|"
```

## Jump repeat, D.C:ish

Use **\*** to start from beginning and continue until first **\***. If * is at the end it works like D.C, otherwise the song will continue after the * character. For example:

```
zplay "q | 7 1 6 2 *| 6 3 5 4 |*"
```

## Repeat notes or sections

Use **+** to repeat note given times or **/** to divide note to given number of subnotes:

```
zplay "1 2+3" # Plays 1 2 2 2
zplay "1 2/3" # Plays 1 (2 2 2)
zplay "1 {2 025}+3" # Plays 1 2 025 2 025 2 025
```

# Control characters

By default capitalized letters are used as control characters. Control characters are used to change different properties during the melody. Control characters can also be overwritten for different purposes.

List of control characters:

- **A** = :amp
- **E** = :env_curve
- **C** = :attack
- **P** = :pan
- **D** = :decay
- **S** = :sustain
- **R** = :release
- **Z** = :sleep
- **X** = :chordSleep
- **I** = :pitch
- **K** = :key

## Pan

Use P1, P1 or P-1

# Slide

**~** starts the slide. Remeber to add slide speed or/and space after the first slide marker.

Slides the next note to next note or group of notes, for example:
```
zplay "q ~ 0 9"
zplay "q ~ 0 123456789"
# Note slide set to 0.4
zplay "q ~0.4 0 1210 "
```

# Melodic patterns

Melodic patterns can also be combined from parameters (A-Z):

```
zplay "AABAB", A: "q 1 3 2 4", B: "q 5 3 4 1"
```

# Alternative degree notation

Ziffers default 0-based notation is based on a musical set theory. Degree based notation can be more intuitive or familiar in some cases:

```
# Play single line using degrees
zplay "z135 2 4 3 1", degrees: true

# Set degree numbers as a default
Ziffers.set_degree_based true

zplay "135 468"
zplay "0 1" # Note that 0 and 1 are the same in this mode
```

Degree based notation can be configured as a default, add this line to: "~/.sonic-pi/init.rb":

```
require '~/ziffers/ziffers.rb'
Ziffers.set_degree_based true
```
