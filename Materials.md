## MaterialPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|MaterialsOffset|[Material\[\]](#material)
|0x4|uint|MaterialCount|
|0x8|uint|ShaderParamCount|
|0xC|uint|MaterialAnimChannelCount|
|0x10|uint|WorkValuesOffset|float\[\]
|0x14|uint|WorkValueCount|
|0x18|uint|VariablesOffset|[MaterialVariable\[\]](#materialvariable)
|0x1C|uint|VariableCount|
|0x20|uint|WorkCallbackDataOffset|[WorkCallbackData](#workcallbackdata)
|0x24|uint||
|0x28|uint|TechniquesOffset|
|0x2C|uint|TechniqueCount|
|0x30|uint||
|0x34|uint|TimerDataOffset
|0x38|uint|AlphaTestTextureCount|
|0x3C|uint|AlphaTestTexturesOffset|[MaterialTexture\[\]](#materialtexture)
|0x40|uint|AvatarFlags|
|0x44|uint|ExtFlags|
|0x48|uint||
|0x4C|uint|DisplayConditionDataOffset|[DisplayConditionData](#displayconditiondata)
|0x50|uint|FurShaderDataOffset|
|0x54|uint||
|0x58|uint||
|0x5C|uint|SamplerDataOffset|
|0x60|uint|FlagWaveDataOffset|
|0x64|uint||

## Material
Offsets from [MaterialPack](#materialpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|NameOffset|
|0x4|uint|Flags|
|0x8|uint|RenderFlags|
|0xC|float3|Color|
|0x18|float|Alpha|
|0x1C|float|AlphaTestRef|
|0x20|uint|TexturesOffset|[MaterialTexture\[\]](#materialtexture)
|0x24|uint|TextureCount|
|0x28|byte|DepthWriteMode|
|0x29|byte|BlendMode|
|0x2A|byte|CullMode|
|0x2B|byte||
|0x2C|byte|StencilValue|
|0x2D|byte|StencilMode|
|0x2E|byte|DepthMode|
|0x2F|byte|ColorWriteMode|
|0x30|uint|TextureAnimGroupIndex|
|0x34|uint|ColorAnimGroupIndex|
|0x38|uint|VariableAnimGroupIndex|
|0x3C|uint|PlaneMatrixAnimGroupIndex|
|0x40|uint|FirstWorkValueIndex|
|0x44|uint|FirstVariableIndex|
|0x48|uint|VariableCount|
|0x4C|uint|TechniquesOffset|[MaterialTechnique\[\]](#materialtechnique)
|0x50|uint|TechniqueCount|
|0x54|uint||
|0x58|ushort|FirstCallbackIndex|
|0x5A|ushort|CallbackCount|
|0x5C|uint|TexturesWithMaskOffset|[MaterialTexture\[\]](#materialtexture)
|0x60|ushort||
|0x62|ushort|MaskTextureIndex|
|0x64|ushort|TimeWorkValueIndex|
|0x66|byte||
|0x67|byte|SpProjTimeIndex|
|0x68|ushort|GBufferWriteFlags|
|0x6A|ushort|SpProjIndex|
|0x6C|uint||
|0x70|uint||

## MaterialTexture
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|TextureIndex|
|0x2|ushort|MipmapSamplerIndex|
|0x4|ushort|SamplerIndex|
|0x6|ushort||

## MaterialTechnique
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ShaderIndex|
|0x4|ushort|Type|[MaterialTechniqueType](#materialtechniquetype)
|0x6|ushort|VariablesUniformBlockIndex|
|0x8|ushort|Flags|[MaterialTechniqueFlags](#materialtechniqueflags)
|0xA|ushort||

## MaterialTechniqueType
|Value|Name|Notes|
|-|-|-|
|0|Opaque||
|1|Translucent||
|4|LightPrepass||
|6|Masked||
|7|GBufferLast||
|8|Refraction||
|9|GBufferBlend||

## MaterialTechniqueFlags
|Value|Name|Notes|
|-|-|-|
|0x1|UseWorkBuffer||

## MaterialVariable
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|byte|Type|
|0x1|byte|Param|
|0x2|ushort|WorkValueIndex|

## WorkCallbackData
Offsets from [MaterialPack](#materialpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|CallbacksOffset|[WorkCallback\[\]](#workcallback)
|0x4|uint|CallbackCount|
|0x8|uint|MaterialIndicesOffset|ushort\[\]
|0xC|uint|MaterialIndexCount|
|0x10|uint|PreCallbacksOffset|
|0x14|uint|PreCallbackCount|[WorkPreCallback\[\]](#workprecallback)
|0x18|uint||

## WorkCallback
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|Type|[WorkCallbackType](#workcallbacktype) or [WorkPreCallbackType](#workprecallbacktype)
|0x2|ushort|Value|

## WorkPreCallback
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|MaterialIndex|
|0x4|ushort|CallbackCount|
|0x6|ushort|FirstCallbackIndex|

## WorkCallbackType
|Value|Name|Notes|
|-|-|-|
|0|MatxView||
|1|EmissiveTime||
|2|RgbTime||
|3|RTime||
|4|AccRgb1||
|5|AccRgb2||
|6|AccRgb3||
|7|AccRgb4||
|8|AccMulRgb1||
|9|AccMulRgb2||
|10|AccMulRgb3||
|11|AccMulRgb4||
|12|AccVal1||
|13|AccVal2||
|14|AccVal3||
|15|AccVal4||
|16|AccMulVal1||
|17|AccMulVal2||
|18|AccMulVal3||
|19|AccMulVal4||
|20|WaterFog||
|21|MatxInvView||
|22|FurShader||
|23|CalcBloom||
|24|CalcColor||
|25|OutLineVal||
|26|ToonId||
|27|VolumeTest||
|28|BaseColor||
|29|BaseVal||
|30|TransVal||
|31|CalcPrjView||
|32|CalcPrjChgView||
|33|CalcPrjDefCall||
|34|CalcPrjAlpha||

## WorkPreCallbackType
|Value|Name|Notes|
|-|-|-|
|0|TransVal||

## DisplayConditionData
Offsets from [MaterialPack](#materialpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DisplayConditionsCount|[DisplayCondition\[\]](#displaycondition)
|0x4|uint|DisplayConditionsOffset|

## DisplayCondition
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Flags|
|0x4|ushort|MaterialIndex|
|0x6|ushort||
|0x8|uint||