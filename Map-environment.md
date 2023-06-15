## EnvironmentPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'NERD'
|0x4|uint|Version|10006
|0x8|uint|VolumesCount|
|0xC|uint|VolumesOffset|[EnvironmentVolume\[\]](#EnvironmentVolume)
|0x10|uint|TreeNodesCount|
|0x14|uint|TreeNodesOffset|[EnvironmentTreeNode\[\]](#EnvironmentTreeNode)
|0x18|uint|PostParamDataOffset|[PostParamsData](#PostParamsData)

## EnvironmentVolume
Offsets from [EnvironmentPack](#EnvironmentPack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ShapeOffset|[EnvironmentShapeBox](#EnvironmentShapeBox) or [EnvironmentShapeSphere](#EnvironmentShapeSphere) or [EnvironmentShapeCylinder](#EnvironmentShapeCylinder) or [EnvironmentShapeUnrotatedBox](#EnvironmentShapeUnrotatedBox) or [EnvironmentShapeUnrotatedCylinder](#EnvironmentShapeUnrotatedCylinder)
|0x4|ushort|ShapeType|[EnvironmentShapeType](#EnvironmentShapeType)
|0x6|ushort|Flags|[EnvironmentVolumeFlags](#EnvironmentVolumeFlags)
|0x8|ushort|Priority|
|0xA|ushort|SubPriority|
|0xC|ushort|MapPartId|
|0xE|ushort|BgmId|
|0x10|byte|LayerId|
|0x11|byte|ReverbId|
|0x12|byte|CaveId|
|0x14|ushort|AreaId|
|0x16|ushort|PostParamsGroupIndex|
|0x18|||Always 0
|0x1C|||Always 0

## EnvironmentShapeType
|Value|Name|Notes|
|-|-|-|
|0|Box||
|1|Sphere||
|2|Cylinder||
|3|UnrotatedBox||
|4|UnrotatedCylinder||

## EnvironmentShapeBox
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x3|RotationMatrix|
|0x30|float3|Center|
|0x3C|float|BoundsRadius|
|0x40|float3|Extent|

## EnvironmentShapeSphere
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Center|
|0xC|float|Radius|

## EnvironmentShapeCylinder
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x3|RotationMatrix|
|0x30|float3|Center|
|0x3C|float|BoundsRadius|
|0x40|float|Radius|
|0x44|float|Height|

## EnvironmentShapeUnrotatedBox
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Center|
|0xC|float|BoundsRadius|
|0x10|float3|Extent|

## EnvironmentShapeUnrotatedCylinder
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x30|float3|Center|
|0x40|float|Radius|
|0x44|float|Height|

## EnvironmentVolumeFlags
|Value|Name|Notes|
|-|-|-|
|0x2|Bgm||
|0x4|Indoor||

## EnvironmentTreeNode
Offsets from [EnvironmentPack](#EnvironmentPack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|uint|ChildNodeIndicesOffset|ushort[]
|0x1C|uint|VolumeIndicesOffset|ushort[]
|0x20|ushort|ChildNodeIndicesCount|
|0x22|ushort|VolumeIndicesCount|

## PostParamsData
Offsets from [EnvironmentPack](#EnvironmentPack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsCount|
|0x4|uint|GroupsOffset|[PostParamsGroup\[\]](#PostParamsGroup)
|0x8|uint|TimeIntervalsCount|
|0xC|uint|TimeIntervalsOffset|[PostParamsTimeInterval\[\]](#PostParamsTimeInterval)
|0x10|uint|ParamBlocksCount|
|0x14|uint|ParamBlocksOffset|[PostParamsParamBlock\[\]](#PostParamsParamBlock)
|0x18|uint|CloudSkyParamsCount|
|0x1C|uint|CloudSkyParamsOffset|[CloudSkyParams\[\]](#CloudSkyParams) or [CloudSkyParams_V2\[\]](#CloudSkyParams_V2) if CloudDataVersion >= 0x1001
|0x20|uint|CloudPlaneParamsCount|
|0x24|uint|CloudPlaneParamsOffset|[CloudPlaneParams\[\]](#CloudPlaneParams) or [CloudPlaneParams_V2\[\]](#CloudPlaneParams_V2) if CloudDataVersion >= 0x1001
|0x28|uint|CloudParamGroupsCount|
|0x2C|uint|CloudParamGroupsOffset|[CloudParamGroup\[\]](#CloudParamGroup) or [CloudParamGroup_V2\[\]](#CloudParamGroup_V2) if CloudDataVersion >= 0x1001
|0x30|uint|CloudModelParamsCount|
|0x34|uint|CloudModelParamsOffset|[CloudModelParams\[\]](#CloudModelParams)
|0x38|uint|CloudDataVersion|
|0x3C|uint|CloudSidePlaneParamsCount|
|0x40|uint|CloudSidePlaneParamsOffset|[CloudSidePlaneParams\[\]](#CloudSidePlaneParams)

## PostParamsGroup
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|AreaId|
|0x4|uint|TimeIntervalsStartIndex|
|0x8|uint|TimeIntervalsCount|
|0xC|uint||Always 0
|0x10|uint||Always 0
|0x14|uint||Always 0

## PostParamsTimeInterval
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ParamBlockIndex|
|0x4|uint|WeatherBitmap|
|0x8|uint|Flags|[PostParamsTimeIntervalFlags](#PostParamsTimeIntervalFlags)
|0xC|ushort|LightZoneId|
|0xE|ushort||
|0x10|ushort|DayTimeStart|
|0x12|ushort|BlendTime|
|0x14|uint||
|0x18|uint||Always 0
|0x1C|ushort||Always 0
|0x1E|ushort|ColorFilterNearId|
|0x20|uint||Always 0
|0x24|ushort|ColorFilterFarId|
|0x26|ushort|WindId|
|0x28|uint||Always 0
|0x2C|ushort|CloudGroupIndex|
|0x2E|ushort||Always 0
|0x30|ushort|RainBlendTime|
|0x32|ushort||Always 0

## PostParamsTimeIntervalFlags
|Offset|Value|Notes|
|-|-|-|
|0x1|Indoor|
|0x2|CloudPlane|
|0x4|ColorFilterDepthBlend|
|0x8|CloudSky|
|0x10|CloudModel|
|0x20|CloudSidePlane|

## PostParamsParamBlock
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|TonemapStrengthMax|
|0x4|float|TonemapStrengthMin|
|0x8|float|TonemapScale|
|0xC|float|TonemapScaleLast|
|0x10|float|TonemapBloomStrengthMax|
|0x14|float|TonemapBloomStrengthMin|
|0x18|float|TonemapBloomScale|
|0x1C|float|TonemapBloomScaleLast|
|0x20|float|TonemapHistogramLow|
|0x24|float|TonemapHistogramHigh|
|0x28|float||
|0x2C|float|BloomBorderThreshold|
|0x30|float|BloomBorderStrength|
|0x34|float|BloomBorderThreshold2|
|0x38|float|BloomBorderStrength2|
|0x3C|float|BloomBorderMax|
|0x40|float[5]|BloomWeight|
|0x54|float[5]|BloomSaturation|
|0x68|float[5]|BloomBlurStrength|
|0x7C|float[5]|BloomBlurOffset|
|0x90|float[5]|BloomBlurDeviation|
|0xA4|float|BloomEmissiveStrength|
|0xA8|uint|BloomBlurKernelSize|
|0xAC|float|BloomLensSub|
|0xB0|float|BloomLensMul|
|0xB4|uint|BloomLensMax|
|0xB8|float|BloomLensRot|
|0xBC|float|BloomLensWeight|
|0xC0|float|BloomLensDecay|
|0xC4|float|BloomLensStrength|
|0xC8|float|BloomLensParamMax|
|0xCC|float|BloomLensUVDecay|
|0xD0|float|GodRayWeight|
|0xD4|float|GodRayDecay|
|0xD8|float|GodRayStrength|
|0xDC|float|TSSAORadius|
|0xE0|float|TSSAOIntensityMul|
|0xE4|float|TSSAOIntensityPow|
|0xE8|float|TSSAOOutputStrength|
|0xEC|float|TSSAOPostBlurStrength|
|0xF0|float|TSSAOLuminanceCorrection|
|0xF4|float|DepthOfFieldPixelRatio|
|0xF8|float|DepthOfFieldDistance|
|0xFC|float|DepthOfFieldRange|
|0x100|float|DepthOfFieldStrength|
|0x104|float|DepthOfFieldAperture|
|0x108|float|DepthOfFieldBlend|
|0x10C|uint|DepthOfFieldScaleLevel|
|0x110|uint|DepthOfFieldFocusIndex|
|0x114|float|DepthOfFieldFocusRatio|
|0x118|float|DepthOfFieldFocusMin|
|0x11C|float|ColorFilterDepthBlendNear|
|0x120|float|ColorFilterDepthBlendFar|
|0x124|float|ColorFilterDepthBlendFalloff|
|0x128|float|ColorFilterDepthBlendStrength|
|0x12C|float[3]|ShadowMapLightRange|
|0x138|float[3]|ShadowMapLightOffset|
|0x144|float|ShadowMapAngle|
|0x148|float[3]|ShadowMapTargetSize|
|0x154|float[3]|ShadowMapTileSize|
|0x160|float[3]|ShadowMapDepthBias|
|0x16C|float|RainStrengthMax|
|0x170|float|RainDarkness|
|0x174|float|RainSpeed|
|0x178|float|RainPitch|
|0x17C|float|RainYaw|
|0x180|float4[3]|RainLayerColor|
|0x1B0|float[3]|RainLayerRange|
|0x1BC|float[3]|RainLayerFrequencyHor|
|0x1C8|float[3]|RainLayerFrequencyVert|
|0x1D4|float[3]|RainLayerRotation|
|0x1E0|float[3]|RainLayerSpeed|
|0x1EC|float|RainWindStrength|
|0x1F0|uint|Flags|[PostParamsParamBlockFlags](#PostParamsParamBlockFlags)

## PostParamsParamBlockFlags
|Offset|Value|Notes|
|-|-|-|
|0x1|DepthOfFieldEnable|
|0x2|DepthOfFieldHighQuality|
|0x4|DepthOfFieldAutoFocus|

## CloudParamGroup
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float[2]|PlaneHeight|
|0x8|ushort[2]|SkyParamsIndex|
|0xC|ushort[2]|PlaneParamsIndex|
|0x10|ushort[2]|ModelParamsIndex|

## CloudParamGroup_V2
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CloudParamGroup](#CloudParamGroup)||
|0x14|ushort[2]|SidePlaneParamsIndex|
|0x18|uint||Always 0
|0x1C|uint||Always 0

## CloudSkyParams
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Color1|
|0xC|float3|Color2|
|0x18|float|Height|
|0x1C|float|Curvature|
|0x20|float3|DetailScrollSpeed|
|0x2C|float|DetailNoiseFactor|
|0x30|float|DetailNoiseThreshold|
|0x34|float|DetailFrequency|
|0x38|float|SideScrollSpeed|
|0x3C|float|UpScrollSpeed|
|0x40|float|Roundness|
|0x44|float|Roughness|
|0x48|float|NoiseFactor|
|0x4C|float|NoiseThreshold|
|0x50|float||
|0x54|float||
|0x58|float||
|0x5C|float||

## CloudSkyParams_V2
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CloudSkyParams](#CloudSkyParams)||
|0x60|float|ScrollRotation|

## CloudPlaneParams
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Color1|
|0xC|float3|Color2|
|0x18|float|Scale|
|0x1C|float|SideScrollSpeed|
|0x20|float|UpScrollSpeed|
|0x24|float|Roundness|
|0x28|float|Frequency|
|0x2C|float|NoiseFactor|
|0x30|float|NoiseThreshold|
|0x34|float|Flatness|
|0x38|float|Roughness|
|0x3C|float|Brightness|
|0x40|float|Specular|
|0x44|float||
|0x48|float||
|0x4C|float|InnerRange|
|0x50|float|InnerFrequency|
|0x54|float||
|0x58|float|LayerStart|
|0x5C|float|LayerEnd|
|0x60|float|LayerFrequency|
|0x64|float|LayerRoundness|
|0x68|float|LayerRoughness|
|0x6C|float|LayerSideScrollSpeed|
|0x70|float|LayerUpScrollSpeed|
|0x74|float||

## CloudPlaneParams_V2
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CloudPlaneParams](#CloudPlaneParams)||
|0x78|float|ScrollRotation|
|0x7C|float|HoleRadius|
|0x80|float2|HolePosition|
|0x88|float3|HoleFogColor|
|0x94|float|HoleFogDensity|
|0x98|float|HoleFogRange|

## CloudModelParams
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|Color1|
|0xC|float3|Color2|
|0x18|float|SideScrollSpeed||
|0x1C|float|UpScrollSpeed|
|0x20|float|HeightFogRange|
|0x24|float|HeightFogDensity|

## CloudSidePlaneParams
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|[CloudPlaneParams](#CloudPlaneParams)||
|0x78|float|ScrollRotation|
|0x7C|float|Max|
|0x80|float|Min|
|0x84|float|FadeDistance|