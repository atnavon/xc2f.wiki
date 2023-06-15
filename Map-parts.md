## MapPartData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|PartsOffset|[MapPart\[\]](#MapPart)
|0x4|uint|PartsCount|
|0x8|uint|AnimatedPartsCount|
|0xC|uint|InstanceAnimationsInstancesOffset|[Instance\[\]](https://github.com/atnavon/xc2f/wiki/map-instance-chunk#Instance)
|0x10|uint|InstanceAnimationsOffset|[MapPartInstanceAnimation\[\]](#MapPartInstanceAnimation)
|0x14|uint||Always 0
|0x18|uint|InstanceAnimationsCount|
|0x1C|uint||Always 0
|0x20|uint|NodeAnimationsOffset|[MapPartNodeAnimation\[\]](#MapPartNodeAnimation)
|0x24|uint|NodeAnimationsCount|
|0x28|uint|StaticPartsCount|
|0x2C|uint|MatricesOffset|float4x4[]
|0x30|uint|MatricesCount|
|0x34|uint|MapPartsCount|
|0x38|uint|SwitchDataOffset|[MapPartSwitchData](#MapPartSwitchData)
|0x3C|uint|Flags|[MapPartDataFlags](MapPartDataFlags)

## MapPartDataFlags
|Offset|Value|Notes|
|-|-|-|
|0x1|Switches|

## MapPart
Offsets from [MapPartData](#MapPartData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|NameOffset|char[]
|0x4|uint|InstanceIndex|
|0x8|ushort|Id|
|0xA|ushort|Flags|[MapPartFlags](#MapPartFlags)
|0xC|byte|AnimationStart|
|0xD|byte|AnimationSpeed|
|0xE|ushort|MatrixIndex|
|0x10|ushort|NodeAnimationIndex|
|0x12|ushort|InstanceAnimationIndex|
|0x14|ushort|SwitchGroupIndex|
|0x16|ushort||Always 0

## MapPartFlags
|Value|Name|Notes|
|-|-|-|
|0x1|AnimationLoop||
|0x2|AnimationRandomStart||
|0x4|NodeAnimation||
|0x10|InstanceAnimation||
|0x20|Matrix||
|0x80|Switch||
|0x200|StartHidden||

## MapPartInstanceAnimation
Offsets from [MapPartData](#MapPartData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Translation|
|0xC|float3|Rotation|
|0x18|float3|Scale|
|0x24|uint||Always 0
|0x28|uint||Always 0
|0x2C|uint||Always 0
|0x30|uint|Flags|[MapPartInstanceAnimationFlags](#MapPartInstanceAnimationFlags)
|0x34|uint|ChannelsOffset|[MapPartInstanceAnimationChannel\[\]](#MapPartInstanceAnimationChannel)
|0x38|uint|ChannelsCount|
|0x3C|ushort|TimeMin|
|0x3E|ushort|TimeMax|
|0x40|uint||Always 0
|0x44|uint||Always 0
|0x48|uint||Always 0
|0x4C|uint||Always 0
|0x50|uint||Always 0

## MapPartInstanceAnimationFlags
|Offset|Value|Notes|
|-|-|-|
|0x1|Translation|
|0x2|RotationX|
|0x4|RotationY|
|0x8|RotationZ|
|0x10|Scale|

## MapPartInstanceAnimationChannel
Offsets from [MapPartData](#MapPartData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|KeyframesOffset|[MapPartInstanceAnimationKeyframe\[\]](#MapPartInstanceAnimationKeyframe)
|0x4|ushort|Type|[MapPartInstanceAnimationChannelType](#MapPartInstanceAnimationChannelType)
|0x6|ushort|KeyframesCount|
|0x8|ushort|TimeMin|
|0xA|ushort|TimeMax|

## MapPartInstanceAnimationChannelType
|Value|Name|Notes|
|-|-|-|
|0|TranslationX||
|1|TranslationY||
|2|TranslationZ||
|3|RotationX||
|4|RotationY||
|5|RotationZ||
|6|ScaleX||
|7|ScaleY||
|8|ScaleZ||

## MapPartInstanceAnimationKeyframe
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|SlopeOut|
|0x4|float|SlopeIn|
|0x8|float|Value|
|0xC|uint16|Time|
|0xE|uint16|Flags|

## MapPartNodeAnimation
Offsets from [MapPartData](#MapPartData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|TimeMin|
|0x2|ushort|TimeMax|
|0x4|uint|CollisionOffAnimationOffset|[MapPartParamAnimation](#MapPartParamAnimation)
|0x8|uint||Always 0

## MapPartParamAnimation
Offsets from [MapPartData](#MapPartData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|KeyframesOffset|[MapPartParamAnimationKeyframe](#MapPartParamAnimationKeyframe)
|0x4|ushort||Always 0
|0x6|ushort|KeyframeCount|
|0x8|ushort|TimeMin|
|0xA|ushort|TimeMax|

## MapPartParamAnimationKeyframe
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|Value|
|0x4|ushort|Time|
|0x6|ushort||Always 0

## MapPartSwitchData
Offsets from [MapPartData](#MapPartData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsOffset|[MapPartSwitchGroup\[\]](#MapPartSwitchGroup)
|0x4|uint|GroupsCount|
|0x8|uint|SwitchesOffset|[MapPartSwitch\[\]](#MapPartSwitch)
|0xC|uint|SwitchesCount|

## MapPartSwitchGroup
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|SwitchesStartIndex|
|0x2|ushort|SwitchesCount|

## MapPartSwitch
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|Flags|[MapPartSwitchFlags](#MapPartSwitchFlags)
|0x2|byte|Id|
|0x4|ushort|AnimationTimeMin|
|0x6|ushort|AnimationTimeMax|
|0x8|uint||Always 0
|0xC|uint||Always 0
|0x10|uint||Always 0
|0x14|uint||Always 0
|0x18|uint||Always 0
|0x1C|uint||Always 0
|0x20|uint||Always 0

## MapPartSwitchFlags
|Offset|Value|Notes|
|-|-|-|
|0x1|Animation|
|0x2|Loop|