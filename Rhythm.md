# Rhythm

Ziffers has multiple ways of defining rhythm:

- Note length characters or list notation to indicate the rhythm within the melody
- Rhythmic patterns for defining drum lines using samples or midi
- Rhythmic motive that overwrites the rhythm for the melody

## Note length charactes with a midi flag

Integers can be parsed as midi notes using **midi** flag and sent to virtual synths to play drum lines, for example:

```
# 12 kick - 90 hihat
zplay "|: q 12 90 (12 12) 90 :4|", midi: true, port: "loopmidi", channel: 1
```

Same rhythm can also be defined as more re-usable rhythmic pattern. It is easier to change the midi mapping using capital letters to indicate the kicks and hits in the rhythm:

```
# 12 kick - 90 hihat
zplay "|: q K H (K K) H :4|", K: 12, H: 90, port: "loopmidi", channel: 1
```

## Rhythmic patterns

All capital characters can be assigned for sample use in root level or via **use** parameter. Note that some characters may overwrite other control characters like 'A', but it doesnt matter if you are not using that control character.

```
zplay "|: X O e XX q O :4|", X: :bd_tek, O: :drum_snare_soft # Assign X and O for samples

# Same using **use** parameter
zplay "|: X O e XX q O :4|", use: {"X": :bd_tek, "O": :drum_snare_soft}

# Sleep and other sample opts can be defined in hash
zplay "|: O q X X X X :4|", X: :bd_tek, O: {sample: :ambi_choir, rate: 0.3, sleep: 0}

# Sample or midi mapping can also be edited in separate hash object
n = {
  B: :bd_tek,
  K: :drum_snare_soft,
  H: {sample: :drum_cymbal_closed, amp: 0.2}
}

# Reuses existing n mapping:
zplay "(B H) (B (H H)) (BK H) ((BK B) H)", groups: true, use: n

# Re-use the same pattern with midi (could also be changed in n-hash):
zplay "(B H) (B (H H)) (BK H) ((BK B) H)", B: 60, H: 70, K: 90, groups: true, port: "loopmidi"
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

## Rhythmic motive

Rhrythmic motive will overwrite all note lengths defined within the melody.

```
zplay "0 1 2 3", rhythm: [0.25,0.25,0.5]
sleep 1
zplay "0 1 2 3", rhythm: (ring 0.25,0.25,0.5)
```  

Rhythmic motives can be modified separately from the melody, which can be easier way of finding pleasant rhytmic motives:

```
z1 "0 1 2 3", rhythm: "|: q e e q e e :3|: e e q h :4|"
z2 "(1..8)?", key: :c3, rhythm: "eeq"
```

TBD! Enumerable example.
