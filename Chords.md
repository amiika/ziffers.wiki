# Chords

Chords can be played using roman numerals: i ii iii iv v vi vii

```
zplay "|: i vi v :|" # Play chords as a sequence using default chord length of 1

zplay "|: iv 123 iii 234 ii 432 i 123 :|", chord_sleep: 0 # Play chord simultaniously with the melody using **chord_sleep**
```

Custom chords can be played using custom chord syntax **{1,3,5}** or in simultanious mode **zplay "135", groups: true**.

Chord key is assigned with **key** parameter (defaults to major). Alternatively **chord_key** can be used to change the key for the chords.

Chords can be customized by taking more notes from the scale or by using chord names.

Examples using the scale:
```
# * multiply the chord notes by octave
# / take n notes from the scale
zplay "i"   # Plays trichord, same as i/3
zplay "i/1" # Plays root
zplay "i/4" # Plays 7th chord
zplay "i/5" # Plays 9th chord
```

For using chord names see **Sonic Pi:s chord and chord_names** in help. Notice that current key is ignored if the chord_name is used. Set chord name for all chords using **chord_name** or for single chords using **^**.

Examples using the chord names:
```
zplay "i vi", chord_name: :dim
zplay "i vi^dim"
zplay "i vi", chord_name: "m11+"
zplay "i vi^m11+"
zplay "i^maj*2" # Plays chord in two octaves
```

Chords can also be inverted using % char, for example %1 to invert all following chords up by one:
```
zplay "%-2 vii %-1 iii vi %0 ii v %1 i %2 iv", chord_sleep: 1, key: :d, scale: :minor

```

## Arpeggios

You can also create melodies by playing chord arpeggios using G character and chords. You can use subset of ziffers notation to denote chord notes and note lengths (other than that might not work as expected).

Arpeggio subset can be escaped using **'** right after the **G** character. Escaping is useful especially if combined with the note grouping. Alternatively **groups** parameter can be set to false.

Examples:

```
zplay "Gq1231 i ii iii iv v vi vii", groups: false

zplay "G'q0 1 e^2 1 0 1' |: i^7 :3||: %-1 iv^dim7 :3|", key: :d4, scale: :mixolydian

zplay "G'q0 123' |: i^7 :4||: %-1 iv :4|", groups: true # Plays root from the chord and then rest of the chord
```
