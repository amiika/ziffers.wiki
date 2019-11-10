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
zplay "(123..456)?", scale: :hex_sus, port: "loopmidi", channel: 3, groups: false
```

## Play as midi notes

Plays midi notes using space separated midi notation:

```
zplay "|: q 53 53 53 57 h 60 q 53 53 ; h 55 q 60 60 h 57 q 53 53 ; q 55 55 57 55 w 53 :|", midi: true
```

Midi can also be sent to virtual synths to play melody or drums, for example:
```
zplay "|: q 12 90 e 12 12 q 90 :6|", midi: true, port: "loopmidi", channel: 1
```

## Parse degrees from note names

You can also use notation based on note names to parse melody the ziffers notation. In order to use note names you have to use **Z** control character or list notation to define note lengths.

Use zplay with note names by defining the **parsekey**. These two play exactly same melody:
```
zplay "|:Z0.25 cdec:|:ef Z0.5 g:|@:Z0.125 gagf Z0.25 ec:|:c _g^ Z0.5 c:@|", parsekey: :c, key: :e, groups: false
zplay "|:(cdec):|:((ef)g):|@:((ga)(gf)ec):|:((c_g)^c):@|", parsekey: :c, key: :e, groups: false
```

## Custom lengths for degrees

Custom lengths can be assigned to each degree using **lengths** parameter. This can be useful in gerative melodies.

```
zplay "1 2 3", lengths: {0=>"h",1=>"q",2=>"h",3=>"q",4=>"e",5=>"e",6=>"q",7=>"q",8=>"e"}
```

## Using sample as a synth

You can also use **zplay** with samples to create new "synths" where **zplay** uses Sonic Pi's pitch or rate parameters to play the degrees. Sample length is kept the same by default, which also affects the produces sound. Alternatively use **rate_based** pitch altering that will also change the sample length.

Note lengths do not affect the sample length by default. Samples can be cut to note length using **cut** where the value is the multiplier for the actual note length, meaning 1 means same as the actual note length and for example 0.95 means slightly less. etc.

Examples:
```
# Pitch based (default)
zplay "q4 4 3 e4 5 | 0 1 2 1 2 3 4 5 | q 2 2 3 | e4 5 e6 4 5 3 4 2 3 2", sample: :guit_e_fifths, start: 0.2, finish: 0.25, amp: 3

# With cut
zplay "q4 4 3 e4 5 | 0 1 2 1 2 3 4 5 | q 2 2 3 | e4 5 e6 4 5 3 4 2 3 2", cut: 1.5, sample: :guit_e_fifths, start: 0.2, finish: 0.25, amp: 3

# Rate based compared to pitch based
zplay "|:q0 1 2 0:|:q 2 3 h4:|@:e4 5 4 3 q2 0:|:q0 _4 ^h0:@|", sample: :ambi_drone, key: "c1", sustain: 0.25, rate_based: true
zplay "|:q0 1 2 0:|:q 2 3 h4:|@:e4 5 4 3 q2 0:|:q0 _4 ^h0:@|", sample: :ambi_drone, key: "c1", sustain: 0.25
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
