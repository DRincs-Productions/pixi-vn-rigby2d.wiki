[**@drincs/pixi-vn-rigby2d**](../index.md)

***

[@drincs/pixi-vn-rigby2d](../globals.md) / RigbyTrackOptions

# Interface: RigbyTrackOptions

Defined in: [src/interfaces/RigbyTrackOptions.ts:2](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L2)

Options of [Rigby.setAnimation](../classes/Rigby.md#setanimation) and [Rigby.addAnimation](../classes/Rigby.md#addanimation).

## Properties

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/interfaces/RigbyTrackOptions.ts:13](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L13)

If true, the animation is stopped when the player continues to the next step.

#### Default

```ts
true
```

***

### loop?

> `optional` **loop?**: `boolean`

Defined in: [src/interfaces/RigbyTrackOptions.ts:6](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L6)

Whether the animation loops until another one replaces it.

***

### mix?

> `optional` **mix?**: `number`

Defined in: [src/interfaces/RigbyTrackOptions.ts:8](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L8)

Crossfade in seconds from the previous animation on the track.

***

### trackIndex?

> `optional` **trackIndex?**: `number`

Defined in: [src/interfaces/RigbyTrackOptions.ts:4](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L4)

The track to play the animation on.
