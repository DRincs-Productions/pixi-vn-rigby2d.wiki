[**@drincs/pixi-vn-rigby2d**](../index.md)

***

[@drincs/pixi-vn-rigby2d](../globals.md) / RigbySequencePlaybackOptions

# Interface: RigbySequencePlaybackOptions

Defined in: [src/interfaces/RigbySequenceOptions.ts:17](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbySequenceOptions.ts#L17)

Serializable options of a whole [Rigby.playSequence](../classes/Rigby.md#playsequence): the timing of the sequence (`loop`,
`loopDelay`, `delay`, `duration`, `alternate`, `playbackRate`, ...; times in seconds) plus the track
options. A sequence has no ease of its own and always starts immediately.

## Extends

- `Omit`\<`TimingOptions`, `"ease"` \| `"spring"` \| `"autoplay"`\>
- `Pick`\<[`RigbyTrackOptions`](RigbyTrackOptions.md), `"trackIndex"` \| `"completeOnContinue"`\>

## Properties

### alternate?

> `optional` **alternate?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:128

#### Inherited from

`Omit.alternate`

***

### completeOnContinue?

> `optional` **completeOnContinue?**: `boolean`

Defined in: [src/interfaces/RigbyTrackOptions.ts:13](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L13)

If true, the animation is stopped when the player continues to the next step.

#### Default

```ts
true
```

#### Inherited from

[`RigbyTrackOptions`](RigbyTrackOptions.md).[`completeOnContinue`](RigbyTrackOptions.md#completeoncontinue)

***

### delay?

> `optional` **delay?**: `number`

Defined in: node\_modules/.bun/@drincs+pixi-vn@1.10.0+9f53abc11def1649/node\_modules/@drincs/pixi-vn/dist/animejs.d.ts:16

Delay before the animation starts, in seconds.

#### Inherited from

`Omit.delay`

***

### duration?

> `optional` **duration?**: `number`

Defined in: node\_modules/.bun/@drincs+pixi-vn@1.10.0+9f53abc11def1649/node\_modules/@drincs/pixi-vn/dist/animejs.d.ts:14

Duration of one iteration, in seconds.

#### Inherited from

`Omit.duration`

***

### frameRate?

> `optional` **frameRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:131

#### Inherited from

`Omit.frameRate`

***

### id?

> `optional` **id?**: `string` \| `number`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:123

#### Inherited from

`Omit.id`

***

### loop?

> `optional` **loop?**: `number` \| `boolean`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:129

#### Inherited from

`Omit.loop`

***

### loopDelay?

> `optional` **loopDelay?**: `number`

Defined in: node\_modules/.bun/@drincs+pixi-vn@1.10.0+9f53abc11def1649/node\_modules/@drincs/pixi-vn/dist/animejs.d.ts:18

Pause between two iterations of a loop, in seconds.

#### Inherited from

`Omit.loopDelay`

***

### muted?

> `optional` **muted?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:122

#### Inherited from

`Omit.muted`

***

### playbackRate?

> `optional` **playbackRate?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:132

#### Inherited from

`Omit.playbackRate`

***

### priority?

> `optional` **priority?**: `number`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:133

#### Inherited from

`Omit.priority`

***

### reversed?

> `optional` **reversed?**: `boolean`

Defined in: node\_modules/.bun/animejs@5.0.1/node\_modules/animejs/dist/modules/types/index.d.ts:127

#### Inherited from

`Omit.reversed`

***

### trackIndex?

> `optional` **trackIndex?**: `number`

Defined in: [src/interfaces/RigbyTrackOptions.ts:4](https://github.com/DRincs-Productions/pixi-vn-rigby2d/blob/9aebc21da00ea683e103ad496a82aff16d5b4c2a/src/interfaces/RigbyTrackOptions.ts#L4)

The track to play the animation on.

#### Inherited from

[`RigbyTrackOptions`](RigbyTrackOptions.md).[`trackIndex`](RigbyTrackOptions.md#trackindex)
