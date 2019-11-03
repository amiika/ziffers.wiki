# Transforming melodies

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

# Rotate

# Swap

# Augment

# Flex
