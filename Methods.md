# zplay

Plays degrees in some key and scale. Function plays the hash array from **zparse** or parses the string or array first. You should consider preparsing the melody using **zparse** if you are using **zplay** inside **live_loop**.

**zplay** works with strings, integers and arrays, for example:

```
zplay 1 # Plays in :c :major
zplay [1,2,3], key: "f", sleep: 0.25
zplay "w1h2q3"
zplay [[1,1],[2,0.5],[3,0.25]] # Is same as w1h2q3
```

It can also play samples, use samples as synths and send MIDI out messages. Run [examples](https://raw.githubusercontent.com/amiika/ziffers/master/play_tests.rb) in buffer to see various ways to use zplay.

## Custom lengths for degrees

Custom lengths can be assigned to each degree using **lengths** parameter. This can be useful in gerative melodies.

```
zplay "123", lengths: {0=>"h",1=>"q",2=>"h",3=>"q",4=>"e",5=>"e",6=>"q",7=>"q",8=>"e"}
```

## Parse degrees from note names

You can also use notation based on note names to parse melody the ziffers notation. In order to use note names you have to use **Z** control character, fractions or list notation to define note lengths.

Using **zpreparse**-function to parse note names to degrees:
```
print zpreparse "1/4 cdefg - abg", :e
# Prints "1/4 67123 - 453"
```

Use zplay with note names by defining the **parsekey**. These two play exactly same melody:
```
zplay "|:1/4 1231:|:34 2/4 5:|@:1/8 5654 1/4 31:|:1 -5+ 2/4 1:@|", key: :e
zplay "|:1/4 cdec:|:ef 2/4 g:|@:1/8 gagf 1/4 ec:|:c -g+ 2/4 c:@|", parsekey: :c, key: :e
```

## MIDI out for external synths and keyboards

Use **port** and **channel** parameters to play external keyboards or virtual synths.

```
zplay "(123..456)?", scale: :hex_sus, port: "loopmidi", channel: 3
```

## Using sample as a synth

You can also use **zplay** with samples to create new "synths" where **zplay** uses Sonic Pi's pitch or rate parameters to play the degrees. Sample length is kept the same by default, which also affects the produces sound. Alternatively use **rate_based** pitch altering that will also change the sample length.

Note lengths do not affect the sample length by default. Samples can be cut to note length using **cut** where the value is the multiplier for the actual note length, meaning 1 means same as the actual note length and for example 0.95 means slightly less. etc.

Examples:
```
# Pitch based (default)
zplay "554e56 12323456 q 334e56 e75645343", sample: :guit_e_fifths, start: 0.2, finish: 0.25, amp: 3
zplay "554e56 12323456 q 334e56 e75645343", sample: :guit_e_fifths, start: 0.2, finish: 0.25, amp: 3, cut: 1

# Rate based compared to pitch based
zplay "|:q1231:|:q34h5:|@:e5654q31:|:q1_5^h1:@|", sample: :ambi_drone, key: "c1", sustain: 0.25, rate_based: true
zplay "|:q1231:|:q34h5:|@:e5654q31:|:q1_5^h1:@|", sample: :ambi_drone, key: "c1", sustain: 0.25, rate_based: true, cut: 0.5
zplay "|:q1231:|:q34h5:|@:e5654q31:|:q1_5^h1:@|", sample: :ambi_drone, key: "c1", sustain: 0.25
zplay "|:q1231:|:q34h5:|@:e5654q31:|:q1_5^h1:@|", sample: :ambi_drone, key: "c1", sustain: 0.25, cut: 1
```

## Playing with custom character mapping

Ziffers *zplay* can also play rhythms and melodies using custom samples or midi mapping. All capital characters can be assigned for sample use in root level or via **use** parameter. Note that some characters may overwrite other control characters like 'A', but it doesnt matter if you are not using that control character.

```
zplay "|: X O e XX q O :4|", X: :bd_tek, O: :drum_snare_soft # Assign X and O for samples

zplay "|: X O e XX q O :4|", use: {"X": :bd_tek, "O": :drum_snare_soft} # Same using **use** parameter

zplay "|: O q X X X X :4|", X: :bd_tek, O: {sample: :ambi_choir, rate: 0.3, sleep: 0} # Sleep and other sample opts can be defined in hash

n = {
  B: :bd_tek,
  K: :drum_snare_soft,
  H: {sample: :drum_cymbal_closed, amp: 0.2}
}

zplay "(B H) (B (H H)) (BK H) ((BK B) H)", groups: true, use: n # Reuse existing sample or midi mapping

zplay "(B H) (B (H H)) (BK H) ((BK B) H)", B: 60, H: 70, K: 90, groups: true, port: "loopmidi" # Use midi mapping
```

## Custom Samples

Custom samples can be used with direct path or with **sample_dir** parameter and number of the sample:
```
zplay "1 2 3 4", sample: "~/samples/Jungle/Vocals/Bad Boy.wav"
zplay "1 2 3 4", sample_dir: "~/samples/Jungle/Vocals/", sample: 1 # Gets first sample from the directory
```

## zloop

zloop is just a shorthand for **live_loop** and can be played with the same parameters. By default ziffers syntax is preparsed before the loop is started, meaning the same melody will repeat. Alternatively you can use the *seed* parameter to define the random seed for the loop, which will also randomize the content for the every run.

Other than being short and cool, **zloop** and **z0-20** also work better with Markov chains and lsystem **rules**.

Example loops:
```
zloop :bass, "(r D r (D D))", D: :bass_woodsy_c
zloop :beat, "(B H (B B) H)", B: :drum_bass_soft, H: :drum_cymbal_closed, sync: :bass

```
is equivalent to:
```
live_loop :beat do
  zloop :bass, "(r D r (D D))", D: :bass_woodsy_c
end
live_loop :beat, sync: :beat do
  zplay "(B H (B B) H)", B: :drum_bass_soft, H: :drum_cymbal_closed
end
```

Creating randomizing loop with seed:
```
zloop :rnd, "q [1324,2435,4657] e (1..8)?", seed: 1
```

Loops can be stopped by commenting out the content like:
```
zloop :foo, "//4321"
```

It is also possible to use predefined mapping with **use** parameter and predefined loops **z0-z20**.

Example
```
s = { B: :bd_fat, H: :drum_cymbal_closed, C: :bass_voxy_hit_c } # Predefined sample mappings

zloop :beat, "q B H (B B) H", use: s # Named loop

z1 "q B H (B B) H", use: s # Predefined loop :z1

z2 "(r (C C) r (C C) )", use: s # Predefined loop :z2
```

## z0 - z20

There are 20 prenamed loops **z0** to **z20** which are just shorthands for **zloop** (Because you need shorthands for shorthands).

Example:
```
z1 "| h (BH r H) (H r BH) | (BS H S) (HB r (H H)) |", groups: true, B: :drum_bass_hard, H: :drum_cymbal_closed, S: :drum_snare_soft
```

## Sync, cue and wait

Ziffers loops can be controlled using cue, sync and wait. Syncing is required to sync new loops while live coding.

If you forget sync while live coding things will get south!

Sync example:
```
z1 "q 1234"
# Uncomment following row later to sync z2 with z1
# z2 "q 3456", sync: :z1
```

Cues can be assingned with characters assignation in the middle of the melody. This way other loops may wait for the cues and only play partial melody and wait for the next cue:

```
z1 "q 1324 C 4321 4321", C: {cue: :foo}
z2 "q 6666", wait: :foo
```

## Run with Effects

Ziffers methods like **zplay**, **zloop**, **z1** etc. can be run with Sonic Pi FX effects (and some other blocks) by defining **run** array.

Run works with effects and following block. See parameters from Sonic Pi:s documentation.

* with_fx
* with_bpm
* with_swing
* with_cent_tuning
* with_octave

Example:
```
zplay "|:q1234 8 4321:|", run: [
  {with_bpm: 120},
  {with_fx: :echo},
  {with_fx: :bitcrusher, bits: 5 }
]
```

Effects can also be applied to single samples:
```
z1 "B K (B B) K",
  run: [{with_bpm: 120}],
  use: {
    B: :bd_fat,
    K: { sample: :drum_snare_soft, run: [{with_fx: :echo}] }
  }
```

Or all of the samples:
```
z1 "B K (B B) K",
  run: [{with_bpm: 120}],
use: {
  B: :bd_fat,
  K: { sample: :drum_snare_soft },
  run: [{with_fx: :echo}]
}
```

## Adjust parameters

Parameters can be adjusted on the fly using **adjust** and **zrange**. Adjust parameter takes in array or ring. Array is used for fade in and fade out. Ring can be used to continuously adjust some parameter like **pan**.

Examples:
```

z1 "1234567", adjust: {amp: range(0,1,step:0.1).to_a}

z1 "1234567", adjust: {amp: zrange(:linear,0,1,20)}

z1 "1234567", adjust: {pan: zrange(:cubic,-1,1,10).ring}

z1 "q1234567", adjust: {pan: zrange(:expo,-1,1,10).ring.mirror
```

## zrange

**zrange** creates array that can be used in fading etc.  

Available easing / fading functions:

:sine, :quad, :cubic, :quart, :quint, :expo, :circ, :back, :bounce

For visual aid see [easings.net](https://easings.net/).

Examples:

```
quad = (zrange :quad,-1,1,10).ring.mirror
expo = (zrange :expo,0,10,30).ring.mirror
sine = (zrange :cubic,0,30,100).ring.mirror
quint = (zrange :quint,0,20,40).ring.mirror

live_loop :beat do
  with_fx :pan, pan: quad.tick do
    play 60+expo.look
    play 30+sine.look
    play 70+quint.look, amp: 0.1
    sleep 0.1
  end
end
```

## zmidi

Plays midi notes using space separated midi notation:

```
zmidi "|: q 53 53 53 57 h 60 q 53 53 ; h 55 q 60 60 h 57 q 53 53 ; q 55 55 57 55 w 53 :|"
```

Midi can also be sent to virtual synths to play melody or drums, for example:
```
zmidi "|: q 12 90 e 12 12 q 90 :6|", port: "loopmidi", channel: 1
```

## zparse

The heart of ziffers. Parses string and returns hashmap that contains parameters to play single note

For example:
```
print zparse "1,2", key: :d
```
Prints:
```
[{:key=>:d, :scale=>:major, :release=>0.5, :sleep=>0.25, :pitch=>0.0, :amp=>1, :pan=>0, :amp_step=>0.5, :note_slide=>0.5, :control=>nil, :skip=>false, :pitch_slide=>0.25, :degree=>1, :note=>62}, {:key=>:d, :scale=>:major, :release=>0.5, :sleep=>0.25, :pitch=>0.0, :amp=>1, :pan=>0, :amp_step=>0.5, :note_slide=>0.5, :control=>nil, :skip=>false, :pitch_slide=>0.25, :degree=>2, :note=>64}]

```

## zarray

Parses integer degree arrays to hash arrays

```
print zarray [1,2]
# [{:key=>:c, :scale=>:major, :release=>1.0, :sleep=>0.25, :pitch=>0.0, :amp=>1, :pan=>0, :amp_step=>0.5, :note_slide=>0.5, :control=>nil, :skip=>false, :pitch_slide=>0.25, :note=>60}, {:key=>:c, :scale=>:major, :release=>1.0, :sleep=>0.25, :pitch=>0.0, :amp=>1, :pan=>0, :amp_step=>0.5, :note_slide=>0.5, :control=>nil, :skip=>false, :pitch_slide=>0.25, :note=>62}]
```

## zparams

Helper that creates array from hash, for example:

```
n = zparse("1,2")
print zparams(n,:note)
# Prints [60,62]
```

# Using ziffers with Sonic Pi methods

Ziffers is meant to provide easy way to write and experiment with melodies. By **zparams** you can easily use ziffers with other Sonic Pi methods such as **play_pattern_timed**. When using standard methods, remember to combine pitch to notes by transposing the arrays.

Example of using Ziffers with default Sonic Pi methods:
```
ievanpolka = \
  "|:q1e11q12|q3113;q2_77^2|q31h1;q.5e4q32|q31h1:|"\
  "|:q5e55q43|q2_77^2;q4e44q32|q3113;q4e44q32|q31h1:|"

n = zparse(ievanpolka,{key:"C", scale:"minor"})
notes = zparams(n, :note)
pitch = zparams(n, :pitch)
notes = [notes,pitch].transpose.map {|x| x.reduce(:+)}
durations = zparams(n, :sleep)

play_pattern_timed notes, durations
```

Look under examples to see other ways to use zparse and other Sonic Pi projects, such as Markov chains.

# Modifying melodies

Ziffers melodies can be changed using during "compile" using **phase**, **inverse**, **offset** or **retrograde**. Some changes can also be done "realtime" during playing, like **detune**.

Inverse, offset and add is guaranteed to work only with the zero based notation. Documentation TBD.

## Phase

Phase can be used to alter the start of the melody causing phasing effect when multiple loops are playing.

Example:
```
z1 "q 1234"
z2 "q 1234", sync: :z1, phase: 0.1
```

## Retrograde

Retrograde inverses the melody. Use **retrograde: true** to inverse the whole melody.

Partial melody **retrograde: [2,4]** where first value is the start index and last valie is the end index.

Splitted melody **retrograde: 3** where value is the number of parts the melody is splitted before the reverse.

## Detune

Detune can be used to alter the tuning of the synths with hz offset. This can be used to produce dissonance or for example binaural frequencies:

```
z1 "P1 q1234", detune: 10
z2 "P-1 q1234"
```
