# Composition

Congratulations! You have found a "hidden" page (for now).

Composing with ziffers can be daunting or just odd. Often you end up with pieces of semi-interesting patterns and even those are lost in the mists of live looping.

Here are some things to help you out finding your own way!

There are countless of ways to start composing. Melody first, chords first or rhythm first ... or maybe at the same time. Some like to throw the old rules to the bin and just wing it somehow. Do whatever feels good.

Composing can be seen as a process that starts either bottom-up or top-down. Either start with the experimentation and use the promising materials or start with structure first. In top-down approach you start with the conceptualization and the song structure thinking about the nature of the parts and relationships between passages.

## Song structure

Typically songs follow a certain structure, like:

Intro -> (Verse -> Chorus) <-> (Bridge -> Solo) -> Outro

Structure can also be organized into sections (A-Z) with a certain length, for example:

Section: 8 measures
Form: AABA (32 measures)

Sections can be combination of themes, verses, choruses or bridges and solos, or whatever. So in this case the example "AABA" could be
(Intro -> Verse -> Chorus), (Verse -> Chorus), (Bridge -> Solo), (Chorus -> Outro)

Instrumental pieces are often composed more freely and may follow some sort of simpler form, like:

Intro -> (Buildup -> Hook) -> Outro

Here buildup is just another word for a verse and hook is a type of instrumental chorus with some earworms in it.

In the live coding setting, it may be difficult to follow such structures, as you are the composer, conductor and the orchestra at the same time (and sometimes the only audience as well). It is still important to have some sort of form in your head. In my book, it doesnt really matter what kind of form the music has, as long as it has some sort of repeating elements to come back to. In my confused mind the music is all about introducing melodically interesting themes, transitioning to new ones and then returning to the old ones that should already feel like familiar, warm and fuzzy.

For a live coding and composition, you could use following simple structure as a guideline:

Intro -> (Theme -> Transition) -> Outro

In AABA form it could mean:

(Intro -> A Theme), (A Theme), (B Theme), (A theme -> Outro)

## Rhythm first

Percussion instruments and rhythm is usually used to outline the form of the song.

In addition of keeping the rhythm, percussions can be used to emphasize transitions between the sections.

It is perfectly fine to start with the percussions to introduce the beat and the general feel of the song. Start with something simple and build it up from there. Percussions don't have to be too complex.

Starting with z0 syncs all following loops automatically. Stopping it will also stop loops z1-z9.

```
z0 "h X", X: :bd_haus # Metronome keeping everything in sync
z1 "q r H", H: :drum_cymbal_closed
```

```
z0 "h (X)<6,8>", X: :bd_haus
z1 "q (H)<4,5>", H: :drum_cymbal_closed
```

Example starting with simple "metronome" drums and adding second drumline. You can also try including the melody or bass lines first, before the expanded drum line.
```
samples = {
  "K": :drum_bass_hard,
  "S": :drum_snare_hard,
  "C": :drum_cymbal_closed,
  "O": :drum_cymbal_open
}

z0 "h K ``S", use: samples

#z1 "[: q K C S C :15] q K K [K K] O", use: samples

#z2 "R=((-3,5)) q 0 R 5 R 2 R 3 R", synth: :blade, scale: :mixolydian

#z3 "[3,4,2] [0,-3,2]", octave: -2, synth: :bass_foundation
```

### Euclidean rhythms

... tbd.

See list of [euclidean rhythms](Euclidean).

## Melody first

... tbd.

##  Chords first

Chord progressions can be one starting point for you exploration. There are a lot of different [chord progressions](https://en.wikipedia.org/wiki/Chord_progression) and better references on how to use them. Here are only few suggestions how to build one using ziffers.

Simple 3 chord progressions:

```
i iv v v
i i iv i
i iv i v
i iv v iv
```

Add variation to your chord progressions.

```
z1 "| q i iv v v | q i iv v i |", synth: :pluck, stretch: 4
z1 "| q i i iv i | q i i iv v |", synth: :pluck, stretch: 4
```

12 bar blues progressions:

```
i i i i iv iv i i v iv i i
i iv i i^7 iv vii^7%-2 iii^7 vi^7%-1 ii^7 v^7 i^7 i^7
...
```

Circle progressions:

```
i iv vii^dim%-1 iii vi ii v^7%-1 i%1
q [: i vi^7%-1 ii v i vi ii v :] [: i i^7 iv iv^min i v i%1 :]
i%1 vii%-2 vi%-2 v^7%-1
```

Chord progressions can be used also for basslines. For example classic boogie woogie stuff or piano backing:
```
zplay "@(q 0 1 2 b3 3 b3 2 1) [: i^7 :4] [: iv^7 :2] [: i^7 :2] v^7 iv^7 i^7 i^7"
zplay "@(q 0 012 012 012) [: i iv i v%-1 i iv v i%2 :]"
```

Ambient chord progressions ...

```
z1 "8.0 vi iv%-2 i v%-2", key: :g, synth: :dark_ambience, release: 6.0, sustain: 2.0, res: 0.5, room: 200, amp: 2.0, decay: 2.0
z2 "1.0 (vi%-2 iv%-2 i%-2 v%-2)@(0 2 1 (0..2)~ 0)", key: :g, synth: :organ_tonewheel, attack: 0.5, decay: 0.5, amp: 0.25
```

Modal interchange ...

```
z1 "(i^dim7 viib%-1 vif^i7%-3 viig^madd13%-1)@(q 0 1 e [3 2,2 3] q [1,0])", synth: :pluck
```
