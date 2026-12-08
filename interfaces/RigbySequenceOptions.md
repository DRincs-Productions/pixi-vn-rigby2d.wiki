[**@drincs/pixi-vn-rigby2d**](../index.md)

***

[@drincs/pixi-vn-rigby2d](../globals.md) / RigbySequenceOptions

# Interface: RigbySequenceOptions

Defined in: [src/interfaces/RigbySequenceOptions.ts:5](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/b0c621539f948632eaf711f77499b3ae78714bcb/src/interfaces/RigbySequenceOptions.ts#L5)

Options of one entry of [Rigby.playSequence](../classes/Rigby.md#playsequence). All times are in seconds.

## Extends

- `Pick`\<[`RigbyTrackOptions`](RigbyTrackOptions.md), `"loop"` \| `"mix"`\>

## Properties

### delay?

> `optional` **delay?**: `number`

Defined in: [src/interfaces/RigbySequenceOptions.ts:9](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/b0c621539f948632eaf711f77499b3ae78714bcb/src/interfaces/RigbySequenceOptions.ts#L9)

Delay in seconds before the animation starts.

***

### duration?

> `optional` **duration?**: `number`

Defined in: [src/interfaces/RigbySequenceOptions.ts:7](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/b0c621539f948632eaf711f77499b3ae78714bcb/src/interfaces/RigbySequenceOptions.ts#L7)

How long this entry plays, in seconds. Defaults to the animation length.

***

### loop?

> `optional` **loop?**: `boolean`

Defined in: [src/interfaces/RigbyTrackOptions.ts:6](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/b0c621539f948632eaf711f77499b3ae78714bcb/src/interfaces/RigbyTrackOptions.ts#L6)

Whether the animation loops until another one replaces it.

#### Inherited from

[`RigbyTrackOptions`](RigbyTrackOptions.md).[`loop`](RigbyTrackOptions.md#loop)

***

### mix?

> `optional` **mix?**: `number`

Defined in: [src/interfaces/RigbyTrackOptions.ts:8](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/b0c621539f948632eaf711f77499b3ae78714bcb/src/interfaces/RigbyTrackOptions.ts#L8)

Crossfade in seconds from the previous animation on the track.

#### Inherited from

[`RigbyTrackOptions`](RigbyTrackOptions.md).[`mix`](RigbyTrackOptions.md#mix)
