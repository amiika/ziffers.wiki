# Rhythm

Rhythm can be defined in different ways:

- Using note length characters, decimal notation or list notation to indicate the rhythm within the melody
- Defining rhythmic motives that transforms or overwrites the rhythm for the melody

## Rhythmic motive

Rhythmic motives can be modified separately from the melody to find a pleasant rhythm. Definining rhrythmic motive will overwrite all note lengths defined within the melody:

```
zplay "0 1 2 3", rhythm: [0.25,0.25,0.5]
sleep 1
zplay "0 1 2 3", rhythm: (ring 0.25,0.25,0.5)
```

Rhythmic motives can also be defined and changed in loops:

```
z1 "0 1 2 3", rhythm: "qeeqee"*3+"eeqh"*4
z2 "{1..8}~", key: :c3, rhythm: "eeq"
```

## Note length mapping

Custom lengths can be assigned to each note using lengths parameter. This can be useful in gerative melodies:

```
zplay "1 2 3", rhythm: {0=>"h",1=>"q",2=>"h",3=>"q",4=>"e",5=>"e",6=>"q",7=>"q",8=>"e"}
```

TBD! Enumerable example.

## Schillinger resultants

TBD! Document schilliger rhythm

**:major**, **:minor**, **:secondary**

**:third**, **:complementary**


## Euclidean rhythm

Euclidean rhythms can be used to create rhythms or complex rhythmic variation to melodies.

Syntax: {onbeat}<2,4>{offbeat} where {offbeat} is optional (defaults to "r").

```
# Basic syntax spreads everything inside a {} set
z1 "q {X}<2,4>", X: :bd_haus

# Set { } can be divided to multiple sets using ;
z1 "q {X;S}<2,4>", X: :bd_haus, S: :drum_snare_soft

# Third parameter rotates the euclid circle
z1 "q {X;S}<3,6,1>", X: :bd_haus, S: :drum_snare_soft

# Last parameter defines the separator which is added between every "point of the euclidean circle".
# This changes the separator from " " to " H "
z1 "q {X;S}<6,9,3, H >", X: :bd_haus, S: :drum_snare_soft, H: :drum_cymbal_closed

# Sets can also be defined for offbeat points using {}<>{} syntax
z1 "q {X;S}<5,8>{H;Z}", X: :bd_haus, S: :drum_snare_soft, H: :drum_cymbal_closed,

# And the whole thing can also be used with the melodies
z1 "{e 1 3;e 5 2}<5,7>{6;8}"

# Variance for the euclidean rhythms can be defined using arrays that will cycle with the loops
z1 "q {X;SX}<A,8>{H;XZ}", A: [3,4,7], X: :bd_haus, S: :drum_snare_soft, H: :drum_cymbal_closed, Z: :bd_zum
```

# Rhythm with MIDI

## Note length charactes with a midi flag

Integers can be parsed as midi notes using **midi** flag and sent to virtual synths to play drum lines, for example:

```
# 12 kick - 90 hihat
zplay "[: q 12 90 (12 12) 90 :4]", midi: true, port: "loopmidi", channel: 1
```

Same rhythm can also be defined as more re-usable rhythmic pattern. It is easier to change the midi mapping using capital letters to indicate the kicks and hits in the rhythm:

```
# 12 kick - 90 hihat
zplay "[: q K H (K K) H :4]", K: 12, H: 90, midi: true, port: "loopmidi", channel: 1
```
