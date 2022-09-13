# Composition

Congratulations! You have found a "hidden" page (for now).

Composing with ziffers can be daunting or just odd. Often you end up with pieces of semi-interesting patterns and even those are lost in the mists of live looping.

Here are some things to help you out finding your own way!

There are countless of ways to start composing. Melody first, chords first or rhythm first ... or maybe at the same time. Some like to throw the old rules to the bin and just wing it somehow. Do whatever feels good.

## Rhythm first


## Melody first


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
