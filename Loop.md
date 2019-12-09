## zloop

zloop is just a shorthand for **live_loop** and can be played with the same parameters. By default ziffers syntax is parsed everytime the loop starts from the beginning (which is bit crazy but allows randomization in every loop cycle). The randomization can be controlled using **seed** parameter to define the spesific seed for the loop.

To repeat the same melody use **parse: true**, which will parse the given melody beforehand.

Other than being short and cool, **zloop** and **z0-20** also work with **rules** making it possible to change the markov chain or lsystem rules on the fly.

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
zloop :rnd, "q [1324,2435,4657] e (1..8)?", seed: 1, groups: false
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

zloop :beat, "q B H (B B) H", use: s # Named loop

z1 "q B H (B B) H", use: s # Predefined loop :z1

z2 "(r (C C) r (C C) )", use: s # Predefined loop :z2
```

# Cyclic patterns

Cyclic patterns can be created by assigning arrays to capital characters. Array values will cycle:

```
z1 "e A H B H A H B", A: ["X","S"], B:["H","Z"], X: :bd_haus, S: :drum_snare_soft, H: :drum_cymbal_closed, Z: :bd_zum
```

## z0 - z20

There are 20 prenamed loops **z0** to **z20** which are just shorthands for **zloop** (Because you need shorthands for shorthands).

Example:
```
z1 "| h (BH r H) (H r BH) | (BS H S) (HB r (H H)) |", B: :drum_bass_hard, H: :drum_cymbal_closed, S: :drum_snare_soft
```

## Sync, cue and wait

Ziffers loops can be controlled using cue, sync and wait. Syncing is required to sync new loops while live coding.

If you forget sync while live coding things will get south!

Sync example:
```
z1 "q 1 2 3 4"
# Uncomment following row later to sync z2 with z1
# z2 "q 3 4 5 6", sync: :z1
```

Cues can be assingned with characters assignation in the middle of the melody. This way other loops may wait for the cues and only play partial melody and wait for the next cue:

```
z1 "q 1 3 2 4 C 4 3 2 1 4 3 2 1", C: {cue: :foo}
z2 "q 6 6 6 6", wait: :foo
```

## Cycle options and transformations

Options and transformations can be applied only for certain runs of the loop. Use **cycle**, **on** and **range** to define which cycles the given options or transformations are applied:

```
# This will do the retrograde for every other cycle of the loop
z1 "q 0 2 1 3", cycle: { on: 2, retrograde: true }

# This set the loop length to 6 and do the inverse from 4 to 6.
z2 "q 0 2 1 3", cycle: { on: 6, range: (4..6), inverse: true }
```

Parameters support lambdas which allows randomized values etc. for example:
```
z1 "q 0 1 2 3 4", cycle: { on: 2, pan:->(){ rrand_i(-1,1) } }
```

Multiple transformations can also be applied in an array:
```
z1 "q 0 1 2", cycle: [
  { on: 3, inverse: true },
  { on: 4, retrograde: true }
]
```
