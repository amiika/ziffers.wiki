# Rhythm

Ziffers has multiple ways of defining rhythm:

- Note length characters that indicates the rhythm within the melody
- Rhythmic patterns for defining drum lines using samples or midi
- Rhythmic motive that overwrites the rhythm for the melody

## Note length charactes with midi flag

Integers can be parsed as midi notes using **midi** flag and sent to virtual synths to play drum lines, for example:

```
# 12 kick - 90 hihat
zplay "|: q 12 90 e 12 12 q 90 :6|", midi: true, port: "loopmidi", channel: 1
```

## Rhythmic patterns

All capital characters can be assigned for sample use in root level or via **use** parameter. Note that some characters may overwrite other control characters like 'A', but it doesnt matter if you are not using that control character.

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
