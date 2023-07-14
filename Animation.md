## AnimationHeader
Stored as a [relocatable binary](https://github.com/atnavon/xc2f/wiki/relocatable-binary)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'MINA'
|0x4|uint|Version|4
|0x8|[AnimationBinding*](#animationbinding)|Data|

## AnimationBinding
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|void*|RuntimeVftable|
|0x8|ushort|RuntimeRefCount|
|0xA|ushort|RuntimeRefType|
|0x10|void*|RuntimeAllocData|
|0x18|[Animation*](#animation)|Animation|
|0x20|ushort*|BoneIndices|
|0x28|uint|BoneIndicesCount|
|0x30|[ExtraTrackAnimationBinding*](#extratrackanimationbinding)|ExtraTrackBindings|
|0x38|uint|ExtraTrackBindingsCount|

## Animation
Can be [UncompressedAnimation](#uncompressedanimation), [CubicAnimation](#cubicanimation) or [PackedCubicAnimation](#packedcubicanimation) depending on type
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|void*|RuntimeVftable|
|0x8|ushort|RuntimeRefCount|
|0xA|ushort|RuntimeRefType|
|0x10|void*|RuntimeAllocData|
|0x18|char*|Name|
|0x20|byte|Type|[AnimationType](#animationtype)
|0x21|byte|SpaceMode|[AnimationSpaceMode](#animationspacemode)
|0x22|byte|PlayMode|[AnimationPlayMode](#animationplaymode)
|0x23|byte|BlendMode|[AnimationBlendMode](#animationblendmode)
|0x24|float|Fps|
|0x28|float|FpsRcp|
|0x2C|uint|FramesCount|
|0x30|[AnimationNotify*](#animationnotify)|Notifies|
|0x38|uint|NotifiesCount|
|0x40|[AnimationLocomotion*](#animationlocomotion)|Locomotion|

## AnimationType
|Value|Name|Notes|
|-|-|-|
|0|Uncompressed|
|1|Cubic|
|2|Empty|
|3|PackedCubic|

## AnimationSpaceMode
|Value|Name|Notes|
|-|-|-|
|0|Local|
|1|Model|

## AnimationPlayMode
|Value|Name|Notes|
|-|-|-|
|0|Loop|
|1|Single|

## AnimationBlendMode
|Value|Name|Notes|
|-|-|-|
|0|Blend|
|1|Add|

## AnimationNotify
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|Time|
|0x8|char *|Name|
|0x10|void*|Value|

## AnimationLocomotion
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Axis|
|0x10|float|FpsRcp|
|0x18|float4*|Frames|
|0x20|uint|FramesCount|

## UncompressedAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[Animation](#animation)|Base|
|0x48|Transform*|Transforms|
|0x50|uint|TransformsCount|

## CubicAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[Animation](#animation)|Base|
|0x48|[CubicAnimationTrack*](#cubicanimationtrack)|Tracks|
|0x50|uint|TracksCount|

## CubicAnimationTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CubicVec3Curve*](#cubicvec3curve)|TranslationCurves|
|0x8|uint|TranslationCurvesCount|
|0x10|[CubicQuatCurve*](#cubicquatcurve)|RotationCurves|
|0x18|uint|RotationCurvesCount|
|0x20|[CubicVec3Curve*](#cubicvec3curve)|ScaleCurves|
|0x28|uint|ScaleCurvesCount|

## CubicFloatCurve
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|Time|
|0x4|float4|Curve|eval with dot(Curve, float4(Alpha³, Alpha², Alpha, 1))

## CubicVec3Curve
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|Time|
|0x4|float4|XCurve|
|0x14|float4|YCurve|
|0x24|float4|ZCurve|

## CubicQuatCurve
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|Time|
|0x4|float4|XCurve|
|0x14|float4|YCurve|
|0x24|float4|ZCurve|
|0x34|float4|WCurve|

## PackedCubicAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[Animation](#animation)|Base|
|0x48|[PackedCubicAnimationTrack*](#packedcubicanimationtrack)|Tracks|
|0x50|uint|TracksCount|
|0x58|float4*|Vec3Curves|
|0x60|uint|Vec3CurvesCount|
|0x68|float4*|QuatCurves|
|0x70|uint|QuatCurvesCount|
|0x78|ushort*|Times|
|0x80|uint|TimesCount|

## PackedCubicAnimationTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[PackedCubicAnimationSubTrack](#packedcubicanimationsubtrack)|TranslationTrack|
|0xC|[PackedCubicAnimationSubTrack](#packedcubicanimationsubtrack)|RotationTrack|
|0x18|[PackedCubicAnimationSubTrack](#packedcubicanimationsubtrack)|ScaleTrack|

## PackedCubicAnimationSubTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|TimeStartIndex|
|0x4|uint|CurvesStartIndex|
|0x8|uint|TimeEndIndex|

## ExtraTrackAnimationBinding
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[ExtraTrackAnimation*](#extratrackanimation)|ExtraTrackAnimation|
|0x8|ushort*|TrackIndices|
|0x10|uint|TrackIndicesCount|

## ExtraTrackAnimation
Can be [UncompressedExtraTrackAnimation](#uncompressedextratrackanimation) or [CubicExtraTrackAnimation](#cubicextratrackanimation) depending on type
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|void*|RuntimeVftable|
|0x8|char*|Name|
|0x10|byte|Type|[AnimationType](#animationtype)
|0x11|byte|BlendMode|[AnimationBlendMode](#animationblendmode)

## UncompressedExtraTrackAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[ExtraTrackAnimation](#extratrackanimation)|Base|
|0x18|float*|Values|
|0x20|uint|ValuesCount|

## CubicExtraTrackAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[ExtraTrackAnimation](#extratrackanimation)|Base|
|0x18|[CubicExtraTrackAnimationTrack*](#cubicextratrackanimationtrack)|Tracks|
|0x20|uint|TracksCount|

## CubicExtraTrackAnimationTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CubicFloatCurve*](#cubicfloatcurve)|ValueCurves|
|0x8|uint|ValueCurvesCount|
