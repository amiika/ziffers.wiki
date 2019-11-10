# Combinatorics

Combinatorics creates enumeration from the given melody. Combinations are played on the fly so it is possible to play large combinations like:
```
zplay "e 0 1 2 3 4 5 6 7 8 9 E T", scale: :chromatic, permutation: 12 # This would play for years
```

Created combinations can be also be transformed using **Transformations**, like reverse, retrograde etc.

Whole enumeration can also be transformed using **transform_enum: true**, but it will try to create an array of arrays from the enumeration which can lead to program failure if the enumeration is too big to fit into the memory. When transforming enumerations it is also possible to disable other combination spesific transformations using **transform_singe: true**.

## Permutation

Create permutation from the melody

```
z1 "q 0 1 2 3", permutation: 2
```

## Combination

Create combination from the melody

```
z1 "q 0 1 2 3", combination: 2
```

## Repeated Permutation or Combination

Create repeated permutation or combination

```
z1 "q 0 1 2 3", permutation: 2, repeated: true
# or
z1 "q 0 1 2 3", combination: 2, repeated: true
```

## Iteration

Iterate melody in parts

```
z1 "q 0 1 2 3", iteration: 2
```
