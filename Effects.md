# Adjusting parameters

Parameters can be adjusted on the fly using **adjust** and **zrange**. Adjust parameter takes in array or ring. Array is used for fade in and fade out. Ring can be used to continuously adjust some parameter like **pan**.

Examples:
```

z1 "1234567", adjust: {amp: range(0,1,step:0.1).to_a}

z1 "1234567", adjust: {amp: zrange(:linear,0,1,20)}

z1 "1234567", adjust: {pan: zrange(:cubic,-1,1,10).ring}

z1 "q1234567", adjust: {pan: zrange(:expo,-1,1,10).ring.mirror
```

## Lambdas

Alternatively use labdas to change any parameter.

Examples:
```
zplay "q 0 1 3 2 4 5 6 7 8 9", adjust: ->(ziff){ ziff[:pan] = rrand_i(-1,1) }
zplay "q 0 1 3 2 4 5 6 7 8 9", adjust: { pan: ->(){rrand_i(-1,1)} }
```

# zrange

**zrange** creates array that can be used in fading etc.

Available easing / fading functions:

:sine, :quad, :cubic, :quart, :quint, :expo, :circ, :back, :bounce

For visual aid see [easings.net](https://easings.net/).

Examples:

```
quad = (zrange :quad,-1,1,10).ring.mirror
expo = (zrange :expo,0,10,30).ring.mirror
sine = (zrange :cubic,0,30,100).ring.mirror
quint = (zrange :quint,0,20,40).ring.mirror

live_loop :beat do
  with_fx :pan, pan: quad.tick do
    play 60+expo.look
    play 30+sine.look
    play 70+quint.look, amp: 0.1
    sleep 0.1
  end
end
```

# Adjusting samples

Sample options can also be adjusted separately:

```
m = {
  K: { sample: :drum_heavy_kick, amp: zrange(:linear,0,1,20), pan: [0,1,-1].ring},
  S: { sample: :drum_snare_soft, amp: [0.25,0.5,1.0,1.5,1.0,0.5].ring },
  H: { sample: :drum_cymbal_closed, amp: zrange(:sine,0,1,20), pan: zrange(:sine,-1,1,20).ring.mirror },
  O: { sample: :drum_cymbal_open, amp: ->(){rrand 0.5, 2.0}}
}

z1 "h (KH H) (SH H) (KH KH) (SH O)", O: ["H","O"], use: m
```

Note that use of **adjust** will override any sample spesific options.

# Running with effects

Ziffers methods like **zplay**, **zloop**, **z1** etc. can be run with Sonic Pi FX effects (and some other blocks) by defining **run** array. Benefit of using **run** compared to normal block is that effects with **run** can be changed during the the loop.

Run works with [fx effects](https://github.com/samaaron/sonic-pi/blob/master/etc/doc/cheatsheets/fx.md) and following blocks. See parameters from Sonic Pi:s documentation:

* with_fx
* with_bpm
* density
* with_swing
* with_cent_tuning
* with_octave

Example:
```
zplay "|q1 2 3 4 | 4 3 2 1|", run: [
  {with_bpm: 120},
  {with_fx: :echo},
  {with_fx: :bitcrusher, bits: 5 }
]
```

Effects can also be applied to samples using **run_each**:
```
z1 "B K (B B) K",
  run: [{with_bpm: 120}],
  use: {
    B: :bd_fat,
    K: { sample: :drum_snare_soft, run_each: [{with_fx: :echo}] }
  }
```

Or all of the samples:
```
z1 "B K (B B) K",
  run: [{with_bpm: 120}],
use: {
  B: :bd_fat,
  K: { sample: :drum_snare_soft },
  run_each: [{with_fx: :echo}]
}
```

## Adjusting Effects

Effects can also be adjusted on the fly using ring or array. Rings can be used to create continuous change and arrays as fade in or fade out. Normally using **run** the adjusting happens at the start of the loop, alternatively **run_each** will adjust the parameters for each degree or sample.

```
# Phase parameter is adjusted at the start of the loop
z1 "q 1 3 2 4", run: [
  {with_fx: :ixi_techno, phase: zrange(:sine, 0.01,1.0,10).ring.mirror}
]

# Phase parameter is adjusted for each degree in the melody
z2 "e 0 1 2 3 4 5 6 7 8 7 6 5 4 3 2 1 0", run_each: [
  {with_fx: :flanger, phase: zrange(:sine, 0.05,1.0,10).ring.mirror}
]
```

## Adjusting sample Effects

Sample effects can also be adjusted:

```
m = {
  K: { sample: :drum_heavy_kick, pan: [0,1,-1].ring},
  S: { sample: :drum_snare_soft, amp: [0.25,0.5,1.0,1.5,1.0,0.5].ring,
       run_each: [{with_fx: :wobble, phase: zrange(:quint,0.1,5.0,10).ring.mirror}] },
  H: { sample: :drum_cymbal_closed, pan: zrange(:sine,-1,1,20).ring.mirror,
       run_each: [{with_fx: :ixi_techno, phase: ->(){rrand 0.01,0.1}}] },
  O: { sample: :drum_cymbal_open, amp: ->(){rrand 0.5, 2.0}}
}

z1 "h (KH H) (SH H)", use: m
```

# Detune

Detune can be used to alter the tuning of the synths with hz offset. This can be used to produce dissonance or for example binaural frequencies:

```
z1 "P1 q1234", detune: 10
z2 "P-1 q1234"
```
