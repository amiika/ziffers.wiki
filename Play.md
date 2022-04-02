# zparse

Parses melody to hash array. Preparsing the melody using **zparse** is useful if you want to do transformations or play the parsed notes inside **live_loop**.

```
use_synth :piano

a = zparse "q 0 2 1 4"

b = a.inverse

c = a.retrograde

d = a.inverse.retrograde

e = a.transpose -3

zplay (a*2+b*2+c*2+d*2+b+e)*2
```

# zplay

Plays ziffers syntax that is by default represented as pitch class integers 0-9.

**zplay** works with strings, integers and arrays, for example:

```
zplay 1 # Plays in :c :major
zplay [1,2,3], key: "f", sleep: 0.25
zplay "w1 h2 q3"
zplay [[1,1],[2,0.5],[3,0.25]] # Is same as w1 h2 q3
zplay rrand_i(1000, 100000000000000), sleep: 0.25 # Integer is parsed as a melody by default
zplay rrand_i(1000, 100000000000000), parse_chord: true # Use parse_chord to parse integer as chord
```

It can also play samples, use samples as synths and send MIDI out messages. Run [examples](https://raw.githubusercontent.com/amiika/ziffers/master/play_tests.rb) in buffer to see various ways to use zplay.

## Change synths

Change [synths](https://github.com/samaaron/sonic-pi/blob/master/etc/doc/cheatsheets/synths.md) using **synth** parameter or **use_synth** before the zplay method.

```
use_synth :blade
zplay "q 0 1 2 3"
zplay "q 0 1 2 3", synth: :chipbass
```

## MIDI out for virtual or external synths and keyboards

Use **port** and **channel** parameters to play external keyboards or virtual synths. Send chord notes to different channels using **chord_channel**.

```
zplay "(123..456)~", scale: :hex_sus, port: "loopmidi", channel: 3
z1 "0 1 2", port: "loopmidi", channel: [0,1] # Send each cycle to different channels
z1 "0 1 2", port: "loopmidi", channel: [0,1].ring # Send each pitch to different channels
z1 "026 3", port: "loopmidi", chord_channel: [1,2,3] # Send chord notes to different channels
```

## Parse and play as midi notes

Plays midi notes using space separated midi notation:

```
zplay "[: q 53 53 53 57 h 60 q 53 53 < h 55 q 60 60 h 57 q 53 53 ; q 55 55 57 55 w 53 > :]", midi: true, synth: :piano
```

## Parse degrees from note names

You can also use note names to parse melody to ziffers. In order to use note names you have to use decimal notation or list notation to define note durations.

Use zplay with note names by defining the **parsekey**. These two play exactly same melody:
```
zplay "[: 0.25 c d e c:][: 0.25 e f 0.5 g:] [: [:0.125 g a g f 0.25 e c:] [: 0.25 c _g 0.5 c:] :]", parsekey: :c, key: :e
zplay "[: [c d e c] :] [: [[e f] g] :] [: [: [[g a][g f] e c] :][: [[c _g] c] :] :]", parsekey: :c, key: :g
zplay "bb b #b", parsekey: :c, key: :c # Sharps and flats: bb b #b => b6 6 #6
```

## Using sample as a synth

You can also use **zplay** with samples to create new "synths" where **zplay** uses Sonic Pi's pitch or rate parameters to play the degrees. Sample length is kept the same by default, which also affects the produces sound. Alternatively use **rate_based** pitch altering that will also change the sample length.

Note lengths do not affect the sample length by default (Still ). Samples can be cut to note length using **cut** where the value is the multiplier for the actual note length, meaning 1 means same as the actual note length and for example 0.95 means slightly less. etc.

Examples:
```
# Pitch based (default)
zplay "[: q 4 4 3 e 4 5 | q 0 1 2 1 2 2 4 5 | q 2 2 3 | e 4 5 6 4 5 3 4 2 3 2 :]", sample: :guit_e_fifths, start: 0.2, finish: 0.25, amp: 3

# Pitch vs. rate based sound different on different samples

zplay "h 1 3 2 4 wr", sample: :ambi_choir, rate_based: true
zplay "h 1 3 2 4 wr", sample: :ambi_choir

zplay "h 1 3 2 4 wr", sample: :ambi_glass_rub, rate_based: true, cut: 1.5
zplay "h 1 3 2 4 wr", sample: :ambi_glass_rub, cut: 1.5
```

## Custom Samples

Custom samples can be used with direct path or with **sample_dir** parameter and number of the sample:
```
zplay "1 2 3 4", sample: "~/samples/Jungle/Vocals/Bad Boy.wav"
zplay "1 2 3 4", sample_dir: "~/samples/Jungle/Vocals/", sample: 1 # Gets first sample from the directory
```

## Rhythmic patterns using samples

All capital characters can be assigned for sample use in root level or via **use** parameter. Note that some characters may overwrite other control characters like 'A', but it doesnt matter if you are not using that control character.

```
zplay "[ D [D D]] hD D", use: { D: :bass_woodsy_c }

zplay "[: q X O e X X q O :2]", X: :bd_tek, O: :drum_snare_soft # Assign X and O for samples

# Same using **use** parameter
zplay "[: q X O e X X q O :2]", use: {"X": :bd_tek, "O": :drum_snare_soft}

# Sleep and other sample opts can be defined in hash
zplay "[: O q X X X X :2]", X: :bd_tek, O: {sample: :ambi_choir, rate: 0.3, sleep: 0}

# Sample or midi mapping can also be edited in separate hash object
n = {
  B: :bd_tek,
  K: :drum_snare_soft,
  H: {sample: :drum_cymbal_closed, amp: 0.2}
}

# Reuses existing n mapping:
zplay "[B H] [B [H H]] [BK H] [[BK B] H]", use: n

# Re-use the same pattern midi instuments using **midi: true** (values could also be changed in hashmap):
zplay "[B H] [B [H H]] [BK H] [[BK B] H]", B: 60, H: 70, K: 90, midi: true, port: "loopmidi"
```

Rhytmic patterns and samples can be defined and modified separately. Breakbeat example:
```
use_bpm 200
breakbeat = "| HB H | HS [H B] | [H B] [H B] | HS [H B] |
             | HB H | HS H     | [H H] [r B] | HS [H H] |"

samples = {
  B: :bd_tek,
  S: :drum_snare_soft,
  H: {sample: :drum_cymbal_closed, amp: 0.2}
}

z1 breakbeat, use: samples
```

## Splitting samples

Samples can be splitted automatically using onset detection algorithm (same as using :onset in Sonic Pi). Splitted samples can be played using generative patterns.

For example:
```
z1 "q 0 1 2 0 (4..6)~ e 5 (0,9)", split: :loop_amen
z1 "q (2 1 5 2)<3,6>(4 2 3 0)", split: :loop_industrial
```

# Calling methods

Methods can be called with zplay using **:method_name** syntax. Methods calls are timed just as any other sample or play events.

Example:
```
define :foo do
  sample :perc_impact1
end

define :bar do |*p|
  sample :drum_cymbal_closed, amp: p[0]
end

zplay "[: q 0 :foo :bar(2) :3] 7"
```

# Comments

Textual notes can be included using **<! ... >** syntax.

Example:
```
zplay "| 2 3 |q <! This is a comment > # 2 | e 4 2 |" # Comment can include notation or text
zplay "|q 2 3 <! | q 1 2 > |  e 4 2 |" # Skips commented measure
```

# Hash notation for options

Ziffers melody options can also be changed using hash notation ***{key: val}**. Ziffers notation is parsed to array of hashes containing the parsed pitch classes and resolved notes.

Hash notation is applied to all pitches that comes after the hash. Alternatively given options can also be applied to list of notes using list notation  ***{key: val}(1..3)**

Examples:
```
parsed = zparse "1"
print parsed # Parsed and resolved melody

parsed = zparse "{sleep: 0.25} 1"
print parsed # Parsed melody with changed note duration

parsed = zparse "{amp:2.5} {amp:3.0}(1 2) 3" # List notation applies to only those values in the list
print parsed.vals(:amp)

a = zparse "h q(1 2) 3" # Works also with note durations
print parsed.durations
```

# Multistaff syntax: ziff & ziffers

**ziff** method is the ultimate playground for fooling around with multiple simultanious melodies. **ziffers** method does the same and also loops the content indefinitely.

**/** symbol denotes a parameter sequence which is parsed to a Hash object which is then passed to a thread populated from the given row. Parameters can include any ziffers parameter including samples, transformations, rhythm, rules etc. etc.

Examples (Christmas edition):

```
# Plays the rows as separate tracks
ziff "
/ synth: :pretty_bell
[:q 2 2 2 4 q. 4 e 3 h 2 q 2 1 2 4 q. 2 e 1 h 0 :] [: 4 e 5 4 3 2 h 3 e 4 3 2 1 h 2 e 3 2 1 0 q. 1 e _ 4 h 4 q ^ 0 1 2 3 h 2 1 :]
[: q 0 0 _ 6 6 ^ 1 _ 6 h ^ 0 q 0 _ 6 ^ 0 0 0 _ 6 h ^ 0 :] [: q 0 e 2 1 h 0 q 0 e 1 0 h _ 6 q 6 e ^ 0 _ 6 h 5 q. 4 e 4 h 4 q 4 6 ^ 0 0 h 0 _ 6 :]
[: q 4 4 4 4 5 4 h 4 q 4 4 4 4 q. 4 e 3 h 2  :] [: h 2 5 5 4 4 3 q 1 0 h _ 6 q 6 ^ 4 4 5 h 4 4 :] / octave: -1,
[: q 0 0 2 2 1 _ 4 h ^ 0 q 0 _ 4 ^ 0 _ 2 4 4 h ^ 0 :] [: h 0 q _ 5 ^ 0 h 1 q _ 4 6 h ^ 0 q _ 3 5 6 r 4 r 2 4 r 3 h 0 4 :] / octave: -1
"
```

Samples can be combines as well as any other ziffers syntax:

```
ziff "
/ synth: :kalimba
h H X / X: :bd_808, H: {sample: :drum_cowbell, amp: 0.025}
h0 h. 2 q 2 h 1 0 3 3 2 1 2 4 4 #3 w. 4 h 2 h. 5 q 4 h 3 2 1 0 _6 2 1 0 0 _6 w. 0 / octave: 1
h4 h. ^ 0 q 0 h _ 6 5 q 5 6 ^ 0 1 h 0 _ 6 4 q 6 ^ 0 h 1 1 _6 1 0 0 h. 0 q 0 h 0 0 _ 1 q 2 3 h 4 4 6 5 5 4 w. 4
h2 h. 4 q 4 h 4 q 5 4 h 3 5 4 4 2 q 4 5 h 5 5 4 6 5 4 h. 3 q 4 h 3 4 _6 0 1 2 q 4 3 h 2 3 q 4 3 w. 2
h0 q 0 _ 6 h 5 4 5 3 q 5 6 h ^0 4 ^ 0 0 1 1 w. _4 h 0 h. _ 3 q 3 h 1 q 2 3 h 4 5 4 ^0 4 5 3 4 w. ^ 0
"
```

Long pieces can be positioned on different lines using line breaks **\\** (Ruby multiline operator and not part of ziffers syntax):
```
ziff "
/ synth: :piano
|[: q 2 2 1 0  | h _ 6 5  | q 2 2 #3 #4  | h 5 #4  | q 5 ^ 0 q. _ 6 e 5  | w 5 :] | \
| q 2 2 3 2  | q. 1 e 0 h 0  | q 2 #3 4 2  | q 5 4 h #3  | h 2 q 2 2  | q 1 0 h _ 6  | w _ 5  |

/ synth: :blade
|[: q 0 e 0 _ 6 q 5 5  | q _ 5 #4 h 2  | q _ 5 5 5 6  | q _ 5 6 h 6  | q _ 5 ^ 2 h 1  | w 0 :] | \
| q _ 5 6 5 5  | h _ 6 5  | q _ 5 5 e 6 5 q 4  | q 0 _ 6 h 5  | h _ 4 q 5 5  | q _ 5 5 5 #4  | w _ 2  |

/ synth: :kalimba
|[: q _ 5 4 3 2  | q _ 3 e 2 1 h 0  | e _ 0 1 q 2 e 1 2 q 3  | q _ 2 3 h 2  | q _ 2 5 h #4  | w _ 2 :] | \
| q _ 0 1 0 e 0 1  | h _ 2 2  | q _ 0 0 1 e 0 1  | q _ 2 2 1 0  | h __ 6 e ^ 0 1 q 2  | q _ 1 2 3 e 2 1  | w _ 0  |

/ synth: :pluck
|[: e __ 5 6 q ^ 0 e _ 3 4 q 5  | q __ 1 2 h 5  | e __ 5 6 q ^ 0 1 1  | q _ #0 #1 h 2  | e _ 0 _ 6 q 5 ^ 2 _ 2  | w __ 5 :] | \
| q __ 5 #4 5 5  | h __ 4 5  | q __ 5 5 4 0  | q __ 0 0 h 1  | h __ 2 e 5 6 q ^ 0  | e __ 3 4 q 5 1 3  | w ___ 5  |
"
```

Parameters can also be randomized using random **(n,n)** or random sequence syntax **(n..n)**. Sequences can be mirrored using **%**.

Example:
```
ziffers "
/ bpm: 30
q (0..3)~ / release: (0.1,1.0)
q 0 1 2 3 / release: (0.1..1.0)
q 5 2 7 3 / amp: (0.1..0.5)%
"
```

# Tracker syntax

Tracker syntax plays the measures in parallel and waits until all the measures in the row are finished. Bars (**|**) are used to separate the tracks.

Example:
```
ztracker "
/ synth: :piano, bpm: 30
w r  | s 0 _ 2 1 2 0 2 1 2 ^ 0 _ 2 1 2 0 2 1 2  | e ___ 5 ^ 2 5 2 _ 5 ^ 2 5 2
w r  | s 0 _ 3 2 3 0 3 2 3 ^ 0 _ 3 2 3 0 3 2 3  | e ___ 1 5 ^ 1 _ 5 1 5 ^ 1 _ 5
w r  | s _ 6 1 0 1 _ 6 ^ 1 0 1 6 1 0 1 _ 6 ^ 1 0 1  | e ___ 4 ^ 1 4 1 _ 4 ^ 1 4 1
w r  | s _ 6 2 1 2 0 2 1 2 6 2 1 2 0 2 1 2  | e __ 0 4 ^ 0 _ 4 0 4 ^ 0 _ 4
w r  | s _ 5 3 2 3 0 3 2 3 5 3 2 3 0 3 2 3  | e ___ 3 ^ 0 3 0 _ 3 ^ 0 3 0
w r  | s _ 6 3 2 3 1 3 2 3 6 3 2 3 1 3 2 3  | e ___ 6 ^ 3 6 3 _ 6 ^ 3 6 3
w r  | s _ 6 5 #4 5 2 5 #4 5 6 5 #4 5 2 5 #4 5  | e ___ 2 6 ^ 2 _ 6 2 6 ^ 2 _ 6
w r  | s 0 _ 5 #4 5 2 5 #4 5 ^ 0 _ 5 #4 5 6 5 #4 5  | e ___ 5 ^ 2 5 2 _ 5 ^ 2 5 2
w r  | s 0 _ 2 1 2 0 2 1 2 ^ 0 _ 2 1 2 0 2 1 2  | e. ___ 5 s ^^ 0 e _ 6 ^ 0 e. __ 5 s ^^ 0 e _ 6 ^ 0
w r  | s 0 _ 3 2 3 0 3 2 3 ^ 0 _ 3 2 3 0 3 2 3  | e. ___ 1 s ^ 3 e 2 3 e. _ 1 s ^ 3 e 2 3
w r  | s _ 6 1 0 1 ^ 0 _ 1 0 1 6 1 0 1 5 1 0 1  | e. ___ 4 s ^ 6 e 5 6 e. _ 4 s ^ 6 e 5 6
w r  | s _ 6 2 1 2 0 2 1 2 6 2 1 2 0 2 1 2  | e. ___ 0 s ^ 2 e 1 2 e. _ 0 s ^ 2 e 1 2
w r  | s _ 5 3 2 3 0 3 2 3 5 3 2 3 0 3 2 3  | e. ___ 3 s ^ 5 e 4 5 e. _ 3 s ^ 5 e 4 5
w r  | s _ 6 3 2 3 1 3 2 3 6 3 2 3 1 3 2 3  | e. ___ 6 s ^^ 1 e 0 1 e. __ 6 s ^^ 1 e 0 1
w r  | s _ 6 5 #4 5 2 5 #4 5 6 5 #4 5 2 5 #4 5  | e. ___ 2 s ^ #4 e #3 #4 e. _ 2 s ^ #4 e #3 #4
w r  | s 0 _ 5 #4 5 ^ #0 _ 5 4 5 ^ 1 _ 5 4 5 ^ 2 _ 5 4 5  | e. ___ 5 s ^ 2 q 5^#0 e. _ 5 s ^ 2 q 5^#0
w r  | s 3 2 1 2 e 3 _ 5 #5 ^ 5 4 3  | e __ 1 5 s ^ 3 2 1 _ 5 e _ 4 ^ 1 s #5 5 4 1
w r  | s 2 1 2 3 e 4 _ 4 5 ^ 4 3 2  | e __ 0 4 s ^ 2 1 0 _ 4 e _ 3 ^ 0 s 5 4 3 0
w r  | s 1 0 _ #5 ^ 0 q 1 s 1 0 _ #5 ^ 0 q 1  | e ___ #5 ^ 3 s ^ 1 0 _ #5 3 e _ 4 ^ 3 s #5 5 4 1
w r  | s 1 0 _ #5 ^ 0 1 _ 4 #4 ^ 3 q 2 e r 2  | e ___ 2 #5 ^1^4 #5 5 ^ 2 4^#0 2
h. r e 4 t 4 3 4 3  | s 3 2 1 2 3 4 5 _ 5 e #5 ^ 5 q 4  | e __ 1 5 ^1^3 5 _ 4 ^ 1 4#5 1
h. r e 3 t 3 2 3 2  | s 2 1 0 1 2 3 4 _ 4 e 5 ^ 4 q 3  | e __ 0 4 ^0^2 4 _ 3 ^ 0 35 0
w r  | s 1 0 _ #5 ^ 0 e 1 _ 2 3 4 #5 ^ 1  | e ___ #5 ^ 3 #5^1 3 _ 4 ^ 1 4#5 1
w r  | e #0 _ 4 #4 ^ 3 q 2 t r r s #0 1 2  | e ___ 2 #5 ^1^4 #5 5 ^ 2 4^#0 s 2 r
w r  | s 5 4 3 2 3 4 5 1 e #5 5 4 3  | e __ 1 5 ^1^3 5 _ 4 ^ 1 4#5 1
w r  | s 4 3 2 1 2 3 4 _ 4 e 5 ^ 4 3 2  | e __ 0 4 ^0^2 4 _ 3 ^ 0 35 0
w r  | s 3 2 1 0 1 2 3 _ #5 e ^ 4 3 2 1  | e ___ #5 ^ 3 #5^1 3 _ 4 ^ 1 4#5 1
w r  | e. #0 s #0 e 1 2 3 2 3 4  | e ___ 2 #5 ^1^4 #5 5 ^ 2 4^#0 2
w r  | s 5 3 2 3 1 3 2 3 5 3 2 3 1 3 2 3  | s __ 1 5 ^ 1 2 _51 3 1 _ 5 1 5 ^ 1 2 _51 3 1 _ 5
w r  | s #5 3 2 3 1 3 2 3 #5 3 2 3 1 3 2 3  | s ___ 4 ^ 1 4 5 14 #5 4 1 _ 4 ^ 1 4 5 14 #5 4 1
w r  | s 4 2 1 2 0 2 1 2 4 2 1 2 0 2 1 2  | s __ 0 4 ^ 0 1 _40 2 0 _ 4 0 4 ^ 0 1 _40 2 0 _ 4
w r  | s 5 3 2 3 0 3 2 3 5 3 2 3 0 3 2 3  | s ___ 3 ^ 0 3 4 03 5 3 0 _ 3 ^ 0 3 4 03 5 3 0
w r  | s 3 1 0 1 _ #5 ^ 1 0 1 3 1 0 1 _ #5 ^ 1 0 1  | s ___ #5 ^ 3 #5 ^ 0 _3_#5 1 _ #5 3 _ #5 ^ 3 #5 ^ 0 _3_#5 1 _ #5 3
w r  | s 4 1 0 1 _ #5 ^ 1 0 1 4 1 0 1 _ #5 ^ 1 0 1  | s ___ 4 ^ 1 4 5 14 #5 4 1 _ 4 ^ 1 4 5 14 #5 4 1
w r  | s 4 2 1 2 _ #5 ^ 2 1 2 4 2 1 2 _ #5 ^ 2 1 2  | s ___ 2 #5 ^ 2 3 _#52 4 2 _ #5 2 #5 ^ 2 3 _#52 4 2 _ #5
w r  | s 4 2 1 2 #0 2 1 2 3 2 1 2 4 2 1 2  | s ___ 5 ^ 2 5 6 25 ^ #0 _ 5 2 _ 5 ^ 2 5 6 25 ^ #0 _ 5 2
w r  | s 5 3 2 3 1 3 2 3 5 3 2 3 4 3 2 3  | s __ 1 5 ^ 1 2 _51 3 1 _ 5 1 5 ^ 1 2 _51 3 1 _ 5
w r  | s #5 3 2 3 1 3 2 3 #5 3 2 3 5 3 2 3  | s ___ 4 ^ 1 4 5 14 #5 4 1 _ 4 ^ 1 4 5 14 #5 4 1
w r  | s 4 2 1 2 0 2 1 2 4 2 1 2 3 2 1 2  | s __ 0 4 ^ 0 1 _40 2 0 _ 4 0 4 ^ 0 1 _40 2 0 _ 4
w r  | s 5 3 2 3 0 3 2 3 5 3 2 3 4 3 2 3  | s ___ 3 ^ 0 3 4 03 5 3 0 _ 3 ^ 0 3 4 03 5 3 0
w r  | s 3 1 0 1 _ #5 ^ 1 0 1 3 1 0 1 _ #5 ^ 1 0 1  | s ___ #5 ^ 3 #5 ^ 0 _3_#5 1 _ #5 3 _ #5 ^ 3 #5 ^ 0 _3_#5 1 _ #5 3
w r  | s 4 1 0 1 _ #5 ^ 1 0 1 4 1 0 1 3 1 0 1  | s ___ 4 ^ 1 4 5 14 #5 4 1 _ 4 ^ 1 4 5 14 #5 4 1
w r  | s 2 1 #0 1 _ #5 ^ 1 #0 1 2 1 #0 1 3 1 #0 1  | s ___ 2 #5 ^ 2 3 _#52 4 2 _ #5 2 #5 ^ 2 3 _#52 4 2 _ #5
w r  | s 2 _ 5 4 5 2 5 4 5 ^ 2 _ 5 4 5 2 5 4 5  | s ___ 5 ^ 2 5 6 25 ^ #0 _ 5 2 _ 5 ^ 2 5 6 25 ^ #0 _ 5 2
w r  | s 1 _ 3 2 3 1 3 2 3 ^ 0 _ 2 1 2 _ 6 ^ 2 1 2  | s ___ 3 ^ 0 3 4 03 5 3 0 _ 2 6 ^ 2 #3 q _62#4
w r  | s 0 _ 2 1 2 0 2 1 2 ^ 0 _ 2 1 2 0 2 1 2  | s ___ 5 ^ 2 5 6 25 ^ 0 _ 5 2 _ 5 ^ 2 5 6 25 ^ 0 _ 5 2
w r  | s 0 _ 3 2 3 0 3 2 3 ^ 0 _ 3 2 3 0 3 2 3  | s ___ 1 5 ^ 1 2 _51 3 1 _ 5 1 5 ^ 1 2 _51 3 1 _ 5
w r  | s _ 6 1 0 1 _ 6 ^ 1 0 1 6 1 0 1 _ 6 ^ 1 0 1  | s ___ 4 ^ 1 4 5 14 6 4 1 _ 4 ^ 1 4 5 14 6 4 1
w r  | s _ 6 2 1 2 0 2 1 2 6 2 1 2 0 2 1 2  | s __ 0 4 ^ 0 1 _40 2 0 _ 4 0 4 ^ 0 1 _40 2 0 _ 4
w r  | s _ 5 3 2 3 0 3 2 3 5 3 2 3 0 3 2 3  | s ___ 3 ^ 0 3 4 03 5 3 0 _ 3 ^ 0 3 4 03 5 3 0
w r  | s _ 6 3 2 3 1 3 2 3 6 3 2 3 1 3 2 3  | s ___ 6 ^ 3 6 ^ 0 _3_6 1 _ 6 3 _ 6 ^ 3 6 ^ 0 _3_6 1 _ 6 3
w r  | s _ 6 5 #4 5 2 5 #4 5 6 5 #4 5 2 5 #4 5  | s ___ 2 6 ^ 2 3 _62 #4 2 _ 6 2 6 ^ 2 3 _62 #4 2 _ 6
w r  | s 0 _ 5 #4 5 2 5 #4 5 ^ 0 _ 5 #4 5 6 5 #4 5  | s ___ 5 ^ 2 5 6 25 ^ 0 _ 5 2 _ 5 ^ 2 5 6 25 ^ 0 _ 5 2
w r  | s 0 _ 2 1 2 0 2 1 6 ^ 0 _ 2 1 6 ^ 0 _ 2 1 ^ 0  | s ___ 5 ^ 2 6 e ^ 0 s _ 6 5 2 _ 5 ^ 2 6 e ^ 0 s _ 6 5 2
w r  | s 1 _ 3 2 3 1 3 2 6 ^ 1 _ 3 2 5 ^ 1 _ 3 2 4  | s ___ 1 5 ^ 2 e 3 s 2 1 _ 5 1 5 ^ 2 e 3 s 2 1 _ 5
w r  | s 1 _ 1 0 1 ^ 0 _ 1 0 1 6 1 0 1 5 1 0 1  | s ___ 4 ^ 1 5 e 6 s 5 4 1 _ 4 ^ 1 5 e 6 s 5 4 1
w r  | s _ 6 2 1 2 0 2 1 5 6 2 1 5 6 2 1 4  | s __ 0 4 ^ 1 e 2 s 1 0 _ 4 0 4 ^ 1 e 2 s 1 0 _ 4
w r  | s _ 5 3 2 3 0 3 2 4 5 3 2 3 6 3 ^ 0 _ 3  | s ___ 3 ^ 0 4 e 5 s 4 3 0 _ 3 ^ 0 4 e 5 s 4 3 0
w r  | s 1 _ 3 2 3 1 3 2 6 ^ 1 _ 3 2 5 ^ 0 _ 3 2 3  | s ___ 6 ^ 3 ^ 0 e 1 s 0 _ 6 3 _ 6 ^ 3 ^ 0 e 1 s 0 _ 6 3
w r  | s _ 6 5 #4 5 5 5 #4 5 6 5 #4 5 ^ 0 _ 5 #4 5  | s ___ 2 6 ^ 3 e #4 s 3 2 _ 6 2 6 ^ 3 e #4 s 3 2 _ 6
w r  | s _ 6 5 #4 5 2 5 #4 5 6 5 #4 5 2 5 #4 5  | s ___ 5 ^ 2 6 e ^ 0 s _ 6 5 2 _ 5 ^ 2 6 e ^ 0 s _ 6 5 2
w r  | s __ 6 ^ 1 3 5 #4 3 2 3 6 #4 ^ 3 1 _ #4 3 2 3  | w ___2___#4__1
w r  | s __ 5 ^ 0 2 #4 5 2 1 2 5 2 ^ 0 _ 5 ^ 2 0 _ 6 ^ 0  | w ___5__0__2
w r  | s 3 1 #0 1 _ 5 ^ 1 #0 1 2 0 _ 6 ^ 0 _ 2 ^ 0 _ 6 ^ 0  | h ___6__1__3__#4 ___5__0__2
w r  | q. _51 e 0 q. _#4_6 e _ 5  | h __2_0 __2__6_1
w r  | w _0_5  | w ___5__2
"
```

Tracker syntax can also be used to call methods from Sonic Pi:

Example:
```
define :b do |*p|
  sample :bd_boom, amp: p[0]
end

define :h do |*p|
  sample :drum_cymbal_closed, amp: p[0]
end

define :z do |*p|
  sample :drum_snare_soft, amp: p[0]
end


ztracker "
q :b        | q :h
e :b(5.0)   |
[:b,:z(3)] | q :h
q :b        | q :h(0.5)
"
```
