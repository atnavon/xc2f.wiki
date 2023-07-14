## AnimationHeader
Stored as a [relocatable binary](https://github.com/atnavon/xc2f/wiki/relocatable-binary)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'MINA'
|0x4|uint|Version|4
|0x8|[AnimationBinding*](#AnimationBinding)|Data|

## AnimationBinding
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|void*|RuntimeVftable|
|0x8|ushort|RuntimeRefCount|
|0xA|ushort|RuntimeRefType|
|0x10|void*|RuntimeAllocData|
|0x18|[Animation*](#Animation)|Animation|
|0x20|ushort*|BoneIndices|
|0x28|uint|BoneIndicesCount|
|0x30|[ExtraTrackAnimationBinding*](#ExtraTrackAnimationBinding)|ExtraTrackBindings|
|0x38|uint|ExtraTrackBindingsCount|

## Animation
Can be [UncompressedAnimation](#UncompressedAnimation), [CubicAnimation](#CubicAnimation) or [PackedCubicAnimation](#PackedCubicAnimation) depending on type
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|void*|RuntimeVftable|
|0x8|ushort|RuntimeRefCount|
|0xA|ushort|RuntimeRefType|
|0x10|void*|RuntimeAllocData|
|0x18|char*|Name|
|0x20|byte|Type|[AnimationType](#AnimationType)
|0x21|byte|SpaceMode|[AnimationSpaceMode](#AnimationSpaceMode)
|0x22|byte|PlayMode|[AnimationPlayMode](#AnimationPlayMode)
|0x23|byte|BlendMode|[AnimationBlendMode](#AnimationBlendMode)
|0x24|float|Fps|
|0x28|float|FpsRcp|
|0x2C|uint|FramesCount|
|0x30|Notify*|Notifies|
|0x38|uint|NotifiesCount|
|0x40|Locomotion*|Locomotion|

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

## UncompressedAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[Animation](#Animation)|Base|
|0x48|Transform*|Transforms|
|0x50|uint|TransformsCount|

## CubicAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[Animation](#Animation)|Base|
|0x48|[CubicAnimationTrack*](#CubicAnimationTrack)|Tracks|
|0x50|uint|TracksCount|

## CubicAnimationTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CubicVec3Curve*](#CubicVec3Curve)|TranslationCurves|
|0x8|uint|TranslationCurvesCount|
|0x10|[CubicQuatCurve*](#CubicQuatCurve)|RotationCurves|
|0x18|uint|RotationCurvesCount|
|0x20|[CubicVec3Curve*](#CubicVec3Curve)|ScaleCurves|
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
|0x0|[Animation](#Animation)|Base|
|0x48|[PackedCubicAnimationTrack*](#PackedCubicAnimationTrack)|Tracks|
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
|0x0|[PackedCubicAnimationSubTrack](#PackedCubicAnimationSubTrack)|TranslationTrack|
|0xC|[PackedCubicAnimationSubTrack](#PackedCubicAnimationSubTrack)|RotationTrack|
|0x18|[PackedCubicAnimationSubTrack](#PackedCubicAnimationSubTrack)|ScaleTrack|

## PackedCubicAnimationSubTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|TimeStartIndex|
|0x4|uint|CurvesStartIndex|
|0x8|uint|TimeEndIndex|

## ExtraTrackAnimationBinding
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[ExtraTrackAnimation*](#ExtraTrackAnimation)|ExtraTrackAnimation|
|0x8|ushort*|TrackIndices|
|0x10|uint|TrackIndicesCount|

## ExtraTrackAnimation
Can be [UncompressedExtraTrackAnimation](#UncompressedAnimation) or [CubicExtraTrackAnimation](#CubicAnimation) depending on type
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|void*|RuntimeVftable|
|0x8|char*|Name|
|0x10|byte|Type|[AnimationType](#AnimationType)
|0x11|byte|BlendMode|[AnimationBlendMode](#AnimationBlendMode)

## UncompressedExtraTrackAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[ExtraTrackAnimation](#ExtraTrackAnimation)|Base|
|0x18|float*|Values|
|0x20|uint|ValuesCount|

## CubicExtraTrackAnimation
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[ExtraTrackAnimation](#ExtraTrackAnimation)|Base|
|0x18|[CubicExtraTrackAnimationTrack*](#CubicExtraTrackAnimationTrack)|Tracks|
|0x20|uint|TracksCount|

## CubicExtraTrackAnimationTrack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CubicFloatCurve*](#CubicFloatCurve)|ValueCurves|
|0x8|uint|ValueCurvesCount|
