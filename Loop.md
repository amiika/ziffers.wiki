## zloop

zloop is just a shorthand for **live_loop** and can be played with the same parameters. By default ziffers syntax is parsed everytime the loop starts from the beginning. The randomization can be controlled using **seed** parameter to define the spesific seed for the loop. There are also 20 prefedined loops **z0 - z20** which can be used as a shorthand for **zloop** (Because you always need shorthands for shorthands):

```
# Play same melody over and over again:
m1 = zparse "q (1..7)~"
z1 m1

# Randomize melody every time loop ends
z2 "q (1..7)~", transpose: -4
```

To repeat the same melody you can also use **parse: true**, which will parse the given melody beforehand. Melodies can also be generated using lambdas. Test following examples one by one:

```
z1 "(1,8)" # Plays random pitches between 1-8
z2 "(1,8)", parse: true # Plays random pitch randomized from between 1-8
z3 rrand_i(1000, 100000000000000), duration: 0.25 # Plays random melody generated from the integer
z4 ->(){rrand_i(1000, 100000000000000)}, duration: 0.25 # Plays random melodies in a loop generated for each run
```

Other than being short and cool, **zloop** and **z0-20** also work with [transformations](Transformations) and [rules](Rules) making it possible to change the melody on the fly.

Example loops:
```
zloop :bass, "[r D r [D D]]", D: :bass_woodsy_c
zloop :beat, "[B H [B B] H]", B: :drum_bass_soft, H: :drum_cymbal_closed, sync: :bass

```
is equivalent to:
```
live_loop :beat do
  zplay "[r D r [D D]]", D: :bass_woodsy_c
end

live_loop :beat, sync: :beat do
  zplay "[B H [B B] H]", B: :drum_bass_soft, H: :drum_cymbal_closed
end
```

Creating randomizing loop with seed:
```
zloop :rnd, "q [1324,2435,4657] e (1..8)~", seed: 1, parse_chords: false
```

Loops can be stopped by commenting out the content like:
```
zloop :foo, "//4 3 2 1"
```

Alternatively loop can be stopped using **stop**:
```
z1 "q 4 3 2 1", stop: true # Stops the loop
z2 "q 4 3 2 1", stop: 3 # Plays 3 times then stops the loop
```

It is also possible to use predefined mapping with **use** parameter and predefined loops **z0-z20**.

Example
```
s = { B: :bd_fat, H: :drum_cymbal_closed, C: :bass_voxy_hit_c } # Predefined sample mappings

zloop :beat, "q B H [B B] H", use: s # Named loop

z1 "q B H [B B] H", use: s # Predefined loop :z1

z2 "[r [C C] r [C C] ]", use: s # Predefined loop :z2


```

## Sync, cue and wait

Ziffers loops can be controlled using cue, sync and wait. Loops can be synced manually or automatically.

Automatic sync:
```
z0 "w 0" # All loops sync to z0 automatically
z1 "q 1 2 3 4"
z2 "q 3 r 5 r", transpose: -7, synth: :fm, sync: :z1
```

Manual sync:
```
z1 "q 1 2 3 4"
z2 "q 3 r 5 r", transpose: -7, synth: :fm, sync: :z1
z3 "| h [BH r H] [H r BH] | [BS H S] [HB r [H H]] |", B: :drum_bass_hard, H: :drum_cymbal_closed, S: :drum_snare_soft, sync: :z1
```

Cues can be assingned with characters assignation in the middle of the melody. This way other loops may wait for the cues and only play partial melody and wait for the next cue:

```
z1 "q 1 3 2 4 C 4 3 2 1 4 3 2 1", C: {cue: :foo}
z2 "q 6 6 6 6", wait: :foo
```

Cues and wait can also be used to create perpentual canons for example the classic canonized version of Frere Jacques could be implemented as follows:

```
fr = zparse "[:q 0 1 2 0:] A [:q 2 3 h4:] B [: [:e 4 5 4 3 q 2 0:] [:q 0 _4 h0:] :] C", synth: :piano, A: {cue: :canon2}, B: {cue: :canon3}, C: {cue: :canon4}

z1 fr
z2 fr, wait: :canon2
z3 fr, wait: :canon3
z4 fr, wait: :canon4
```

## Cycle options and transformations

Options and transformations can be applied only for certain runs of the loop. Use **cycle**, **on** and **range** to define which cycles the given options or transformations are applied:

```
# This will do the retrograde for every other cycle of the loop
z1 "q 0 2 1 3", cycle: { at: 2, retrograde: true }

# This set the loop length to 6 and do the inverse from 4 to 6.
z2 "q 0 2 1 3", cycle: { at: 6, range: (4..6), invert: true }
```

Parameters support lambdas which allows randomized values etc. for example:
```
z1 "q 0 1 2 3 4", cycle: { at: 2, pan:->(){ rrand_i(-1,1) } }
```

Multiple transformations can also be applied in an array:
```
z1 "q 0 1 2", cycle: [
  { at: 3, invert: true },
  { at: 4, retrograde: true }
]
```
