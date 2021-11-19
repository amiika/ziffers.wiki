# zparse

Parses melody to hash array. Preparsing the melody using **zparse** is useful if you want to do transformations or play the parsed notes inside **live_loop**.

```
use_synth :piano

a = zparse "q 0 2 1 4"

b = a.invert

c = a.retrograde

d = a.invert.retrograde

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

Use **port** and **channel** parameters to play external keyboards or virtual synths.

```
zplay "{123..456}~", scale: :hex_sus, port: "loopmidi", channel: 3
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
zplay "[: 0.25 c d e c:][: e f 0.5 g:] [: [:0.125 g a g f 0.25 e c:] [:c _g 0.5 c:] :]", parsekey: :c, key: :e
zplay "[:(c d e c):] [:((e f) g):] [: [:((g a)(g f) e c):][:((c _g) c):] :]", parsekey: :c, key: :g
zplay "bb b #b", parsekey: :c, key: :c # Sharps and flats: bb b #b => b6 6 #6
```

## Using sample as a synth

You can also use **zplay** with samples to create new "synths" where **zplay** uses Sonic Pi's pitch or rate parameters to play the degrees. Sample length is kept the same by default, which also affects the produces sound. Alternatively use **rate_based** pitch altering that will also change the sample length.

Note lengths do not affect the sample length by default (Still ). Samples can be cut to note length using **cut** where the value is the multiplier for the actual note length, meaning 1 means same as the actual note length and for example 0.95 means slightly less. etc.

Examples:
```
# Pitch based (default)
zplay "[: q 4 4 3 e 4 5 | 0 1 2 1 2 2 4 5 | q 2 2 3 | e 4 5 6 4 5 3 4 2 3 2 :]", sample: :guit_e_fifths, start: 0.2, finish: 0.25, amp: 3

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
zplay "( D (D D)) hD D", use: { D: :bass_woodsy_c }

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
zplay "(B H) (B (H H)) (BK H) ((BK B) H)", use: n

# Re-use the same pattern with midi (could also be changed in hashmap):
zplay "(B H) (B (H H)) (BK H) ((BK B) H)", B: 60, H: 70, K: 90, port: "loopmidi"
```

Rhytmic patterns and samples can be defined and modified separately. Breakbeat example:
```
breakbeat = "| q HB H | HS (H B) | (H B) (H B) | HS (H B)  |
             |   HB H | HS H     | (H H) (r B) | HS (H H)  |"

samples = {
  B: :bd_tek,
  S: :drum_snare_soft,
  H: {sample: :drum_cymbal_closed, amp: 0.2}
}

z1 breakbeat, use: samples
```
