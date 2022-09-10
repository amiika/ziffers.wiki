# Composition

Congratulations! You have found a "hidden" page (for now).

Composing with ziffers can be daunting or just odd. Often you end up with pieces of semi interesting patterns and even those are lost in the mists of live looping.

Here are some things to help you out finding your own way!

##  Chord progressions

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

12 bar blues progressions

```
i i i i iv iv i i v iv i i
i iv i i^7 iv vii^7 iii^7 vi^7 ii^7 v^7 i^7 i^
...
```

Chord progressions can be used also for basslines. For example classic boogie woogie stuff:
```
zplay "@(q 0 1 2 b3 3 b3 2 1) [: i^7 :4] [: iv^7 :2] [: i^7 :2] v^7 iv^7 i^7 i^7"
```
