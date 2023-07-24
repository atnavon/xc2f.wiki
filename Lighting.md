## LightPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'TGLD'
|0x4|uint|Version|10008
|0x8|uint|LightDataOffset|[LightData](#lightdata)
|0xC|uint|LightInstanceDataOffset|[LightInstanceData](#lightinstancedata)
|0x10|uint||Always 0
|0x14|uint|FogDataOffset|[FogData](#fogdata)
|0x18|uint||Always 0
|0x1C|uint|TimeDataOffset|[TimeData](#timedata)
|0x20|uint|AnimationDataOffset|[AnimationData](#animationdata)
|0x24|uint|ZoneDataOffset|[ZoneData](#zonedata)
|0x28|uint|Flags|[LightPackFlags](#lightpackflags)
|0x2C|uint|ClipGroupDataOffset|[ClipGroupData](https://github.com/atnavon/xc2f/wiki/map-clipping#clipgroupdata), only if Flags & ClipGroup

## LightPackFlags
|Value|Name|Notes|
|-|-|-|
|0x80|LocalIBL|
|0x10000|ClipGroup|

## LightData
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|LightsCount|
|0x4|uint|LightsOffset|[Light\[\]](#light)
|0x8|uint|TexturesOffset|
|0xC|uint|TexturesCount|
|0x10|uint|AmbientLightCount|
|0x14|uint|DirectionalLightCount|
|0x18|uint|PointLightCount|
|0x1C|uint|SpotLightCount|
|0x20|uint||Always 0
|0x24|uint||Always 0
|0x28|uint|AnimationDataOffset|[AnimationData](#animationdata)
|0x2C|uint|LocalIBLLightCount|

## Light
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ParamsOffset|
|0x4|uint|Type|
|0x8|uint|Flags|[LightFlags](#lightflags)
|0xC|float3|Color|
|0x18|float|Intensity|
|0x1C|float||
|0x20|ushort||Always 0
|0x22|ushort|GroupId|
|0x24|float|Falloff|
|0x28|ushort|AnimationIndex|
|0x2A|ushort|AnimationConstantStartIndex|
|0x2C|ushort|TimeGroupIndex|
|0x2E|ushort|ZoneGroupIndex|

## LightFlags
|Value|Name|Notes|
|-|-|-|
|0x1|DistanceFade||
|0x4|Shadow||
|0x400|ViewSpace||
|0x800|ZoneAlternatives||
|0x10000|Animation||
|0x20000|RotationAnimation||
|0x40000|TranslationAnimation||
|0x2000000|TimeBased||
|0x4000000|NoWeatherBlend||
|0x10000000|Subtractive||

## LightInstanceData
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|InstancesCount|
|0x4|uint|InstancesOffset|[LightInstance\[\]](#lightinstance)
|0x8|uint|TreeNodesCount|
|0xC|uint|TreeNodesOffset|[LightTreeNode\[\]](#lighttreenode)

## LightInstance
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x4|WorldMatrix|
|0x40|float3|BoundsCenter|
|0x4C|float|BoundsRadius|
|0x50|float3|FadePosition|
|0x5C|float|FadeDistance|
|0x60|ushort|ClipGroupIndexPlusOne|
|0x62|ushort|MapPartId|
|0x64|uint||Always 0
|0x68|uint||Always 0
|0x6C|uint||Always 0

## LightTreeNode
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|uint|ChildNodeIndicesOffset|ushort[]
|0x1C|uint|LightIndicesOffset|uint[]
|0x20|ushort|ChildNodeIndicesCount|
|0x22|ushort|LightIndicesCount|

## AnimationData
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|AnimationsCount|
|0x4|uint|AnimationsOffset|[Animation\[\]](#animation)
|0x8|uint|ChannelsCount|
|0xC|uint|ChannelsOffset|[AnimationChannel\[\]](#animationchannel)
|0x10|uint|KeyframesCount|
|0x14|uint|KeyframesOffset|[AnimationKeyframe\[\]](#animationkeyframe)
|0x18|uint|IntKeyframesCount|
|0x1C|uint|IntKeyframesOffset|
|0x20|uint|ConstantsCount|
|0x24|uint|ConstantsOffset|float[]

## Animation
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|ChannelsStartIndex|
|0x2|ushort|ChannelsCount|
|0x4|ushort|TranslationChannelsStartIndex|
|0x6|ushort|TranslationChannelsCount|
|0x8|float|TimeMin|
|0xC|float|TimeMax|

## AnimationChannel
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|KeyframesStartIndex|
|0x4|float|TimeMin|
|0x8|float|TimeMax|
|0xC|ushort|Type|
|0xE|ushort|KeyframesCount|

## AnimationKeyframe
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|SlopeOut|
|0x4|float|SlopeIn|
|0x8|float|Value|
|0xC|uint|Time|

## FogData
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|FogsOffset|[Fog\[\]](#fog)
|0x4|uint|FogsCount|

## Fog
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Color|
|0xC|float3|HorizonColor|
|0x18|float3|SunColor|
|0x24|float|Near|
|0x28|float|Far|
|0x2C|float|Density|
|0x30|float|Falloff|
|0x34|float|HorizonFalloff|
|0x38|float|SunFalloff|
|0x3C|float|GodRayStrength|
|0x40|float|GodRayFalloff|
|0x44|ushort|AnimationIndex|
|0x46|ushort|TimeGroupIndex|
|0x48|ushort|Flags|[FogFlags](#fogflags)
|0x4A|ushort|Type|
|0x4C|ushort|ZoneGroupIndex|
|0x50|float|SkyIntensity|
|0x54|uint||Always 0
|0x58|uint||Always 0

## FogFlags
|Value|Name|Notes|
|-|-|-|
|0x1|Animation||
|0x2|TimeBased||
|0x4|ZoneAlternatives||
|0x400|NoWeatherBlend||

## TimeData
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsCount|
|0x4|uint|GroupsOffset|[TimeGroup\[\]](#timegroup)

## TimeGroup
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|WeatherBitmap|
|0x4|uint|WeathersCount|
|0x8|uint|WeathersOffset|[TimeWeather\[\]](#timeweather)

## TimeWeather
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|WeatherBitmap|
|0x4|uint|IntervalsCount|
|0x8|uint|IntervalsOffset|[TimeWeatherIntervalLight\[\]](#timeweatherintervallight) or [TimeWeatherIntervalFog\[\]](#timeweatherintervalfog)

## TimeWeatherIntervalLight
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Color|
|0xC|float|Intensity|
|0x10|float|ShadowIntensity|
|0x14|float|BlendTime|
|0x18|float|StartTime|

## TimeWeatherIntervalFog
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Color|
|0xC|float3|HorizonColor|
|0x18|float3|SunColor|
|0x24|float|Near|
|0x28|float|Far|
|0x2C|float|HorizonFalloff|
|0x30|float|SunFalloff|
|0x34|float|GodRayStrength|
|0x38|float|GodRayFalloff|
|0x3C|float|BlendTime|
|0x40|float|StartTime|
|0x44|float|Density|
|0x48|float|SkyIntensity|

## ZoneData
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsCount|
|0x4|uint|GroupsOffset|[ZoneGroup\[\]](#zonegroup)

## ZoneGroup
Offsets from [LightPack](#lightpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|LightAlternativesCount|
|0x4|uint|LightAlternativesOffset|[ZoneLightAlternatives\[\]](#zonelightalternatives)
|0x8|uint|ZoneId|
|0xC|uint||Always 0
|0x10|uint||Always 0

## ZoneLightAlternatives
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|ZoneId|
|0x2|ushort|LightIndex|

## GlobalIBLPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'LBIG'
|0x4|uint|Version|20000
|0x8|uint|LightsCount|
|0xC|uint|LightsOffset|[GlobalIBLLight\[\]](#globalibllight)
|0x10|uint|RawDataOffset|byte[]
|0x14|uint|RawDataSize|

## GlobalIBLLight
Offsets from [GlobalIBLPack](#globaliblpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Position|
|0xC|ushort|Priority|
|0x10|float3|AmbientColor|
|0x1C|float|AmbientIntensity|
|0x20|float|SkyIntensity|
|0x24|float|SunIntensity|
|0x28|float3|BoundsMin|
|0x34|float3|BoundsMax|
|0x40|float|BoundsRadius|
|0x44|float4x4|WorldMatrix|
|0x84|uint|NameOffset|char[]
|0x88|uint|ChannelTexturesOffset|[GlobalIBLChannelTexture\[\]](#globaliblchanneltexture)
|0x8C|uint|ChannelTexturesCount|
|0x90|uint|ChannelSHCoefficientsOffset|[GlobalIBLChannelSHCoefficients\[\]](#globaliblchannelshcoefficients)
|0x94|uint|ChannelSHCoefficientsCount|
|0x98|uint|MeshesOffset|[GlobalIBLMesh\[\]](#globaliblmesh)
|0x9C|uint|MeshesCount|
|0xA0|uint||Always 0
|0xA4|uint||Always 0
|0xA8|uint||Always 0
|0xAC|uint||Always 0

## GlobalIBLChannel
|Value|Name|Notes|
|-|-|-|
|0|Sun|
|1|Shadow|
|2|FogSky|
|3|FogSun|
|4|FogHorizon|
|5|Ambient|
|6|Static|

## GlobalIBLChannelSHCoefficients
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float[9]|Red|
|0x24|float[9]|Green|
|0x48|float[9]|Blue|
|0x6C|float[9]||

## GlobalIBLChannelTexture
Offsets from [GlobalIBLPack](#globaliblpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|ends with [TextureDataFooter](https://github.com/atnavon/xc2f/wiki/textures#texturedatafooter)
|0x4|uint|DataSize|
|0x8|uint||Always 0
|0xC|uint||Always 0

## GlobalIBLMesh
Offsets from [GlobalIBLPack](#globaliblpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x4|WorldMatrix|
|0x40|float3|BoundsMin|
|0x4C|float3|BoundsMax|
|0x58|float|BoundsRadius|
|0x5C|uint|VerticesOffset|offset from [GlobalIBLPack](#globaliblpack)::RawData
|0x60|uint|VerticesCount|
|0x64|uint|VerticesStride|
|0x68|uint|IndicesOffset|offset from [GlobalIBLPack](#globaliblpack)::RawData
|0x6C|uint|IndicesCount|
|0x70|uint|IndicesStride|
|0x74|byte|FadeDir|
|0x75|byte|FadeShape|
|0x78|uint|FadeParamsOffset|[GlobalIBLMeshFadeParams](#globaliblmeshfadeparams), only if FadeDir > 0
|0x7C|uint||Always 0
|0x80|uint||Always 0

## GlobalIBLMeshFadeParams
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|byte|Pos|
|0x4|uint|Flags|
|0x8|float3|Size|
|0x14|float3|Center|
