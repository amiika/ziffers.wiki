# Number notation

Ziffers is a numbered musical notation and live code golfing language. Melodies are written using numbers 0-9 or characters 'T' 'E' which can be used in chromatic scale (T=10, E=11).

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

Alternatively degree based notation 1-9 can be used. See [degree notation](#Alternative-degree-based-notation).

# Scales

Ziffers supports all the scales defined in Sonic Pi. See list of supported scales in Sonic Pi's help or directly from the [source](https://www.rubydoc.info/github/samaaron/sonic-pi/SonicPi/Scale). Ziffer's also includes some extra scales described by Oliver Prehn in [Scales of harmonies](https://www.newjazz.dk/Compendiums/scales_of_harmonies.pdf) in [NewJazz](https://newjazz.dk/) page.

Examples:

```
zplay "q 0 1 2 3" # Defaults to :major
zplay "q 0 1 2 3", scale: :minor # Scale from the Sonic pi
zplay "q 0 1 2 3", scale: :jiao # Another one
```

## Scale names

Scale names can be listed in Sonic pi using **scale_names** method or browsed as table in here:

|                 |                |                 |             |               |
| --------------- | -------------- | --------------- | ----------- | ------------- |
| :acem_asiran    | :acem_kurdi    | :acemli_rast    | :aeolian    | :aeolian1b    |
| :aeolian3s      | :aeolian7s     | :ahirbhairav    | :augmented  | :augmented2   |
| :bartok         | :bayati        | :bayati_2       | :bayati_araban | :bestenigar  |
| :bhairav        | :blues_major   | :blues_minor    | :buselik    | :buselik_2    |
| :cargah         | :chinese       | :chromatic      | :diatonic   | :diminished   |
| :diminished2    | :dorian        | :dorian4s       | :dorian5b   | :dorian7s     |
| :dugah          | :dugah_2       | :egyptian       | :enigmatic  | :evcara       |
| :evcara_2       | :evcara_3      | :evcara_4       | :evic       | :evic_2       |
| :ferahfeza      | :ferahfeza_2   | :ferahnak       | :gong       | :gulizar      |
| :harmonic_major | :harmonic_minor | :hex_aeolian   | :hex_dorian | :hex_major6   |
| :hex_major7     | :hex_phrygian  | :hex_sus        | :hicaz      | :hicaz_2      |
| :hicaz_humayun  | :hicaz_humayun_2 | :hicazkar     | :hicazkar_2 | :hindu        |
| :hirajoshi      | :hungarian_minor | :huseyni      | :huseyni_2  | :huzzam       |
| :huzzam_2       | :indian        | :ionian        | :ionian1s   | :ionian5s     |
| :ionian6b       | :isfahan       | :isfahan_2     | :iwato      | :jiao         |
| :karcigar       | :kumoi         | :kurdi         | :kurdili_hicazkar | :kurdili_hicazkar_2 |
| :kurdili_hicazkar_3 | :kurdili_hicazkar_4 | :kurdili_hicazkar_5 | :leading_whole | :locrian |
| :locrian2s      | :locrian6s     | :locrian7b     | :locrian_major | :lydian     |
| :lydian2s       | :lydian3b      | :lydian5s      | :lydian_minor | :mahur       |
| :major          | :major_pentatonic | :marva       | :melodic_major | :melodic_minor |
| :melodic_minor_asc | :melodic_minor_desc | :messiaen1 | :messiaen2 | :messiaen3   |
| :messiaen4      | :messiaen5     | :messiaen6     | :messiaen7  | :minor        |
| :minor_pentatonic | :mixolydian  | :mixolydian1s  | :mixolydian2b | :mixolydian4s |
| :muhayyer       | :neapolitan_major | :neapolitan_minor | :neva | :neva_2    |
| :nihavend       | :nihavend_2    | :octatonic     | :pelog      | :phrygian     |
| :phrygian3s     | :phrygian4b    | :phrygian6s    | :prometheus | :purvi        |
| :rast           | :ritusen       | :romanian_minor | :saba      | :scriabin     |
| :sedaraban      | :sedaraban_2   | :segah         | :segah_2    | :sehnaz       |
| :sehnaz_2       | :sehnaz_3      | :sehnaz_4      | :sevkefza   | :sevkefza_2   |
| :sevkefza_3     | :shang         | :spanish       | :sultani_yegah | :sultani_yegah_2 |
| :super_locrian  | :suzidil       | :suzidil_2     | :suznak     | :suznak_2     |
| :tahir          | :tahir_2       | :todi          | :ussak      | :uzzal        |
| :uzzal_2        | :whole         | :whole_tone    | :yegah      | :yegah_2      |
| :yu             | :zhi           | :zirguleli_hicaz | :zirguleli_hicaz_2 | :zirguleli_suznak |
| :zirguleli_suznak_2 | :zirguleli_suznak_3 |          |             |               |


## Custom scales

Custom scales are also supported (via Sonic Pi monkeypatch). Scale can be generated from array of integers or floats represeting the steps in the scale OR microtonl scales by using [extended Scala notation](https://github.com/xenharmonic-devs/scale-workshop) used by [Scale workshop](https://sevish.com/scaleworkshop).

For custom scale inspiration see for example [Ian Rings collection of scales](https://ianring.com/musictheory/scales/) where each scale has **Interval structure** defined as an array.

Array examples:
```
zplay "0 1 2 3 4 5", synth: :piano, scale: [3, 2, 4, 2, 1] # For from: https://ianring.com/musictheory/scales/2601
zplay "0 4 2 5 6", scale: [0.15, 0.5, 1.0, 1.2, 4.4, 4.5] # Scales can also be decimals
zplay "q 0 1 2 3", scale: [1,2,1.234,2] # Or integers and decimals
```

Scala examples:
```
# Inline example. Wendy Carlos Alpha scale.
z0 "s (-2 5 2 0)+(4 2 1 6)", key: :E4, scale: '''78. 156. 234. 312. 390. 468. 546. 624. 702.''', synth: :dull_bell

# Some example monzos
z0 "s (-2 5 2 0)+(4 2 1 6)", key: :E4, scale: '''[-1 0 1> [-2 0 1> [-3 0 1>'''

# Multiline example
z0 "s (0 4 2 8)+(0 3 2 -2)", key: :D3, scale: '''
3\17
5\17
7\17
10\17
13\17
15\17
17\17
'''
```

In theory it is also possible to construct a scale from any binary number, by constructing a interval structure from the binary, for example [1,0,0,1,0] -> [3,2]. This can be easily done by ziffers **scalenator** method, for example:

```
zplay "e 0 4 3 6 8 2 1", scale: scalenator(100), synth: :piano # Integer as binary
zplay "e 0 4 3 6 8 2 1", scale: scalenator(123), synth: :piano # Test variations
zplay "e 0 4 3 6 8 2 1", scale: scalenator(spread(7,12)), synth: :piano # Also work for euclidean spread (it's just fancy binary)
zplay "e 0 4 3 6 8 2 1", scale: scalenator("foobaba"), synth: :piano # String as binary
zplay "e 0 4 3 6 8 2 1", scale: scalenator("whoisfoobaba?"), synth: :piano # String as binary
```

Scales (and key etc.) can also be changed on the fly:

```
z1 "e 0 1 2 3 4", scale: scalenator("a") # Change to b, c, d or any.
z1 "e 0 1 2 3 4", scale: ->(i,n) {a=["foo","baba","etf"] ; scalenator(a[n%a.length]) } # Or write a lambda
```

Fun times.

## Inline key and scale

Key and scale can be changed also using inline notation. Key can be changed using Scientific Pitch Notation <[a-z0-9]>. Scale can be changed using the scale names or modes <[a-z]>.

Examples:
```
zplay "<c3> 0 1 2 3 <d3> 0 1 2 3 <e3> 0 1 2 3" # Changing keys
zplay "<a> 0 1 2 3 <b> 0 1 2 3 <c> 0 1 2 3" # Changing modes/scales, as a=aeolian, b=locrian etc.
zplay "<major> 0 1 2 3 <minor> 0 1 2 3" # Changing keys
zplay "<a3> <minor> 0 1 2 3 <major> <c4> 0 1 2 3" # Changing both key and scale
```

# Note lengths

Default note length is a whole note **w**, which means 4.0 beats of sleep after the note is played. Note lengths can be changed with characters, list notation or Z notation.

Most common note length are:

- **w** = Whole (Semibreve)
- **h** = Half (Minim)
- **q** = Quarter (Crotchet)
- **e** = Eight (Quaver)
- **s** = Sixteenth (Semiquaver)

Note lengths can be defined for all following notes or for single notes by grouping the note length characters. For example note lengths in Blue bird song can be defined using characters **q** (Quarter notes) for most of the notes and **w** (Whole notes) by grouping the character with the specific note integer:

```
zplay "|q 4 2 4 2 |q 4 5 4 2 |q 3 1 3 1 |q 3 4 3 1 |q 4 2 4 2 |q 4 5 4 2 | w4 |q 4 3 2 1 | w0 |"
```

## List of all note length characters
Got it. Here's the same table formatted as a markdown code block so you can see the raw text. 👍

Markdown

| Character | Fraction | Duration | Name (US) | Name (UK) |
| :--- | :--- | :--- | :--- | :--- |
| `m..` | $14/1$ | $14.0$ | Double dotted maxima | Double dotted large |
| `m.` | $12/1$ | $12.0$ | Dotted maxima | Dotted large |
| `m` | $8/1$ | $8.0$ | Maxima | Large |
| `l..` | $7/1$ | $7.0$ | Double dotted long | Double dotted longa |
| `l.` | $6/1$ | $6.0$ | Dotted long | Dotted longa |
| `l` | $4/1$ | $4.0$ | Long | Longa |
| `d..` | $7/2$ | $3.5$ | Double dotted double whole | Double dotted breve |
| `d.` | $3/1$ | $3.0$ | Dotted double whole | Dotted breve |
| `n` | $8/3$ | $\approx 2.6667$ | Triplet long | Triplet longa |
| `d` | $2/1$ | $2.0$ | Double whole | Breve |
| `w..` | $7/4$ | $1.75$ | Double dotted whole | Double dotted semibreve |
| `w.` | $3/2$ | $1.5$ | Dotted whole | Dotted semibreve |
| `k` | $4/3$ | $\approx 1.3333$ | Triplet double whole | Triplet breve |
| `w` | $1/1$ | $1.0$ | Whole | Semibreve |
| `h..` | $7/8$ | $0.875$ | Double dotted half | Double dotted minim |
| `h.` | $3/4$ | $0.75$ | Dotted half | Dotted minim |
| `c` | $2/3$ | $\approx 0.6667$ | Triplet whole | Triplet semibreve |
| `h` | $1/2$ | $0.5$ | Half | Minim |
| `q..` | $7/16$ | $0.4375$ | Double dotted quarter | Double dotted crotchet |
| `q.` | $3/8$ | $0.375$ | Dotted quarter | Dotted crotchet |
| `p` | $1/3$ | $\approx 0.3333$ | Triplet half | Triplet minim |
| `q` | $1/4$ | $0.25$ | Quarter | Crotchet |
| `e..` | $7/32$ | $0.21875$ | Double dotted 8th | Double dotted quaver |
| `e.` | $3/16$ | $0.1875$ | Dotted 8th | Dotted quaver |
| `g` | $1/6$ | $\approx 0.1667$ | Triplet quarter | Triplet crotchet |
| `e` | $1/8$ | $0.125$ | 8th | Quaver |
| `s..` | $7/64$ | $0.109375$ | Double dotted 16th | Double dotted semiquaver |
| `s.` | $3/32$ | $0.09375$ | Dotted 16th | Dotted semiquaver |
| `a` | $1/12$ | $\approx 0.0833$ | Triplet 8th | Triplet quaver |
| `s` | $1/16$ | $0.0625$ | 16th | Semiquaver |
| `t..` | $7/128$ | $0.0546875$ | Double dotted 32nd | Double dotted demisemiquaver |
| `t.` | $3/64$ | $0.046875$ | Dotted 32nd | Dotted demisemiquaver |
| `f` | $1/24$ | $\approx 0.0416$ | Triplet 16th | Triplet semiquaver |
| `t` | $1/32$ | $0.03125$ | 32nd | Demisemiquaver |
| `u..` | $7/256$ | $0.02734375$ | Double dotted 64th | Double dotted hemidemisemiquaver |
| `u.` | $3/128$ | $0.0234375$ | Dotted 64th | Dotted hemidemisemiquaver |
| `x` | $1/48$ | $\approx 0.0208$ | Triplet 32nd | Triplet demisemiquaver |
| `u` | $1/64$ | $0.015625$ | 64th | Hemidemisemiquaver |
| `o..` | $7/512$ | $\approx 0.0137$ | Double dotted 128th | Double dotted semihemidemisemiquaver |
| `o.` | $3/256$ | $\approx 0.0117$ | Dotted 128th | Dotted semihemidemisemiquaver |
| `y` | $1/96$ | $\approx 0.0104$ | Triplet 64th | Triplet hemidemisemiquaver |
| `o` | $1/128$ | $\approx 0.0078$ | 128th | Semihemidemisemiquaver |
| `j` | $1/192$ | $\approx 0.0052$ | Triplet 128th | Triplet semihemidemisemiquaver |
| `z` | $0/1$ | $0.0$ | No length | No length |

Note that **i**, **v** (chords), **r** (rest) and **b** (flat) are exceptions to a rule that all lower letters are note lengths!

## Decimal notation

Alternatively note lengths can be notated as decimals:

```
zplay "0.25 4 2 4 2 4 5 4 2 3 1 3 1 3 4 3 1 4 2 4 2 4 5 4 2 1.0 4 0.25 4 3 2 1 30.0 0"
```

## Ties

Ties can be created using multiple note length characters. Tied note lengths are summed up for the next degree, for example:

```
# q+e=0.375
zplay "q 0 qe 2 3 4 qe 3 4"
```

## Dotted notes

**.** for dotted notes. First dot increases the duration of the basic note by half of its original value. Second dot half of the half, third dot half of the half of the half ... and so on. For example dots added to Whole note "w." will change the duration to 1.5, second dot "w.." to 1.75, third dot to 1.875.

## Subdivision

Subdivision notation divides the previous note length to equal proportions and can be used to create complex patterns:
```
zplay "[4 2 4 2] [4 5 4 2] [3 1 3 1] [3 4 3 1] [4 2 4 2] [4 5 4 2] 4 [4 3 2 1] 0"
zplay "w [1 2 3 4] h [1 2 3 4] q [1 2 3 4] w [1 2[3 4]] h [ 1 [ 2 [ 3 [ 4 ]]]]"
```

## Triplets

Triplets can be defined using note characters or by list notation, for example:

```
# Triplets with note characters
zplay "q 2 6 a 1 3 2 q 5 1 a 4 3 2"

# Triplets with list notation
zplay "q 2 6 [1 3 2] q 5 1 [4 3 2]"
```

## Parameters

Default note length can also be changed via parameter, for example:
```
zplay "1 2 3", release: 0.25, duration: 0.25
zplay "1 2 3", release: [0.25,0.5].ring, duration: [0.25,0.5].ring # Alternate for each note
z1 "1 2 3", release: [0.25,0.5], duration: [0.25,0.5] # Alternate for each cycle
```

# Rest or silence

Use **r** to create musical rest in the melodies. r can be combined with note length, meaning it will sleep the length of the r, for example:

```
# Play quarter note 1 (D) and then sleep half note and then play half note 2 (E)
zplay "q 1 h r 2", key: :d
```

# Sharp and flat

- **b** is flat
- **\#** is sharp

Sharps and flats are not sticky so you have to use it every time before the note number. For example in key of C: \#0 = C#

# Microtonality

Microtonality is supported using default or custom scales

```
zplay "q (0..7)", synth: :kalimba, scale: :ferahfeza # Default microtonal scales
zplay "q 0 3 2 5 3 6", key: 59.34, scale: [0.3,0.12,1.234,2.2], synth: :kalimba # Custom microtonal key and scale
zplay "q (: {(0.1,2.9)} {(3.1,6.9)} :30)", key: :D, scale: :minor, synth: :kalimba # Microtonal melody within given key and scale
zplay "q {1.1 2.3 3.4}" # Multiple escaped microtonal pitches
```

## Microtonality with MIDI pitch bend

Microtonal notes are automatically converted and sent as pitch bend values. By default Ziffers expect pitch bend range to be +-1 semitones. You have to tweak the sound on your hardware synth / vst and set pitch bend to -1 / +1 semitones. Pitch bend range can be modified using **semitones** parameters, but changing number of semitones will affect the total pitch bend range and the accuracy of the transformed scale.

# Octave change ^ _ or <oct>

Octave can be adjusted up by one using *^* or down by one using *_* for all the following notes. Alternatively octave can be changed directly to given value using *<number>* for example *<1>* to change the octave to 1.

Single octave changes can be grouped to single notes or chords, for example *<2> _3 3* will first change octave to 2 and then next note's octave is set down by one.

Octave is reseted automatically to default when measures are denoted with *|*.

Examples:
```
zplay "q 0 1 2 ^ 0 ^^ 1 2 _ 0 1 2 __ 0 1 2" # Octaves changed for following notes
zplay "q 0 _4 0 ^1 _1^3__2" # Change octave for single notes only
zplay "q 0 <-1> 0 2 <0> 0 1" # Change octave explicitly to certain value for all following notes
zplay "_A A ^A", A: :ambi_choir # Change pitch of the sample
zplay "q 1 2 ^ 3 4 ^ 0 ^ 4 3 ___ 2 1", octave: -1 # Staff octave is set to -1
zplay "1 1__3^3 1<3>3<1>3" # Both syntaxes can be used with chords
zplay "|q _ 0 1 | 0 1 |" # Octaves (and durations) are reseted in each measure
```

# Negative degrees

Using negative degrees is other way to play lower notes. Consider a scale as number line from negative to positive:

```
zplay "-9 -8 -7 -6 -5 -4 -3 -2 -1 0 1 2 3 4 5 6 7 8 9"
```

In most cases it is more intuitive to use -3 than \_4, for example:

```
zplay "q 0 -3 h0"
# VS.
zplay "0 _4 h0"
```

# Escaping degrees {...}

In some cases it might be easier to escape the digits that require more characters than one. To do this you can use the **=** character.

**{12}** character evaluates mathematical operations, but usually its more convenient to use [ruby string interpolation](https://en.wikibooks.org/wiki/Ruby_Programming/Syntax/Literals#Interpolation) #{x+1} etc. which also allows variables/methods.

```
zplay "{-10 12 24}" # Escape multiple pitches
zplay "{1*1} {2*2} {3*3} {4*4}" # Escape and eval single pitches

# Plays degrees [0, 0, 2, 3, 4, 6, 6, 9, 8, 12, 10, 15, 12, 18, 14, 21, 16, 24, 18, 27]
10.times do |n|
  zplay "{#{n*2}} {#{n*3}} "
end
```

## Bars / Measures

**|** Bars can be used to separate melody to array of measures. Measures also start in the default octave and note length, unless explictly stated otherwise.

```
a = zparse "| q _ 0 1 | 2 3 | 5 6 | 7 8 |"
print a.measures # List of measures (List of lists)
print a.measures[2].pcs # Pitch classes from given measure
print a.hash_measures # Measures in hash format
print a.group_measures(2) # Creates matrix of arrays [[[..],[..]],[[..],[..]]]
```

By separating measures you could then do transformations to given measures:
```
measures = a.measures
zplay measures.flatten # Flatten the list for playing
measures[0] = measures[0].retrograde
measures[1] = measures[1].transpose(1)
measures[3] = measures[3].inverse(2)
zplay measures.flatten
```

# Repeats

## [: Basic repeat :]

Use **[: 1 2 :]** as a basic repeat. Repeats can also be recursive for example in Frere Jacques:

```
# Repeat every bar
zplay "[: q 0 1 2 0 :] [: q 2 3 h4 :] [: [: e 4 5 4 3 q 2 0 :][: q 0 _4 h0 :] :]", key: :e, scale: :major
```

## Alternative sections or numbered endings

Use cyclic syntax **<(part) (part)>** in repeats for alternative sections, like "[: 1 2 3 <(4 3 2) (5 4 3)> :]".

Alternative endings in ievan polkka:

```
zplay "[: q 0 e0 e0 0 1 | q 2 0 0 2 <(q 1 -1 -1 1 | q 2 0 h0) (q.4 e3 q 2 1  | q 2 0 h0)> :] "\
  "[: q 4 e4 e4 3 2 | q 1 -1 -1 1 <(q 3 e3 e3 2 1 | q 2 0 0 2) (q 3 e3 e3 2 1 | q 2 0 h0)> :]", key: :g, scale: :minor
```

## Nested cycles

Cycles can be also be nested and include any generative syntax:

```
zplay "[: 0 2 <1 (1,6) <4 7>> :6]" # Cycles with normal repeat
zplay "(: 0 2 <1 (1,6) <4 7>> :6)" # Cycles with generative repeat
```

Cyclic syntax can also be used directly in loops to create alternating patterns:

```
z1 "<q e e q s s s s e e> <0 2 3 5 7 3>", key: :d3, synth: :organ_tonewheel, sustain: 0.1 # Parallel cycles of different sizes
z1 "<1 <2 <3 <4 <5 6>>>>>" # Nested cycles to form simple melodies
z1 "<(1 2) <(2 4) <(3 1) <(4 6) <(5 4) (6 2)>>>>>" # Nested cycles can contain lists
z1 "<[2,5,0] 6 0 <(1,3) (3,6)>>", scale: :ahirbhairav # Or random syntax
z1 "3 <3 6> 7 <2 1> 4 <3 <5 (e (1,4) 3)>>", scale: :bayati # Parallel and nested cycles can be combined
```

# Control characters

By default capitalized letters are used as control characters, for example: **A<0.5>**. Control characters can be used change different properties during the melody. Decimals or text needs to be escaped inside **<>**

List of control characters:

- **A** = :amp
- **E** = :env_curve
- **T** = :attack
- **P** = :pan
- **D** = :decay
- **S** = :sustain
- **R** = :release
- **X** = :chord_duration
- **I** = :pitch
- **K** = :key
- **C** = :channel

Examples:
```
zplay "q P1 0 1 2 P-1 0 3 4"
zplay "q A<0.1> 0 1 2 A<2.0> 0 1 2"
zplay "q C<0.1> 0 1 2 C<2.0> 0 1 2"
zplay "q 0 3 5 [minor] 0 3 5 "
zplay "q 0 3 5 K<g3> 0 3 5 "
zplay "q X0 123 5 3 2 X<0.5> 123 5 3 2"
```

# Accents or Dynamics

**´** and **`** are a shorthands for doubling or halving the amp

```
zplay "0 `1 ´2 ``1 ´´2"
zplay "X `H", X: :bd_boom, H: :drum_cymbal_closed, amp: 2.0 # Same as A<3.0>
```

# Staccato

**'** is a shorthand for halving the release or schrinking the sample

```
zplay "h 0 '0 ''0 '''0"
zplay "A 'A ''A '''A", A: :ambi_choir
```

# Slide

**~** slides trough the "chord". Use <0.0-1.0> to adjust the slide curve.

Slides the next note to next note or group of notes, for example:
```
zplay "q ~09"
zplay "q ~0123"
zplay "q ~<0.1>01910 "
zplay "q2 e 2 1 2 e ~<0.1>25 q. 4 2 e.. ~<0.1>25 4 q ~<0.15>2121", synth: :chiplead
```

# Alternative number modes

## Degree based notation

Ziffers notation defaults to 0-based notation that is based on a musical set theory. Historically ziffers used degree based notation, which can be more intuitive or familiar to some users. Degree based notation is still supported (via parameter), but some set theory based transformations may misbehave if this mode is used.

```
# Set degree numbers as a default
Ziffers.set_degree_based true

zplay "1 3 5 4 6 8"
zplay "0 7" # Note that 0 means rest in degree based notation
```

Degree based notation can be configured as a default, add this line to: "~/.sonic-pi/init.rb":

```
require '~/ziffers/ziffers.rb'
Ziffers.set_degree_based true
```

## Interval numbers

Alternative interval sequencing notation inspired by Frank Zappa. Use **intervals** to define starting point for the sequence. When **intervals** is used number sequence is interpreted as sequence of interval additions. Examples:

```
zplay "s 0 1 0 3 -2 -1 0 1", intervals: 0
zplay "s (0 0 1 1 -1 2 3)+(1 -2)", scale: :chromatic, intervals: 0
z1 "s 3 -3 4 4 -9 2 4 2 -4 6 2 -9 3 -5", scale: :chromatic, intervals: 0
```
