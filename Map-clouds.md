## CloudModelPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'DLMC'
|0x4|uint|Version|10002
|0x8|uint||Always 0
|0xC|uint|ModelsOffset|[CloudModel\[\]](#cloudmodel)
|0x10|uint|ModelsCount|
|0x14|uint|MeshesOffset|[CloudMesh\[\]](#cloudmesh)
|0x18|uint|MeshesCount|
|0x1C|uint|GeometryDataOffset|[CloudGeometryData](#cloudgeometrydata)

## CloudModel
Offsets from [CloudModelPack](#cloudmodelpack)  
Param names are questionable guesswork
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x3|WorldMatrix|
|0x30|float3|BoundsMax|
|0x40|float3|BoundsMin|
|0x50|float3|BoundsCenter|
|0x60|float2|Max|
|0x68|float2|Min|
|0x70|float|Density|
|0x74|float|Roughness|
|0x78|float|NoiseSideFactor|
|0x7C|float|NoiseUpFactor|
|0x80|float|Thickness|
|0x84|float|Expansion|
|0x88|float|NoiseFrequency|
|0x8C|float|Distance|
|0x90|float|NoiseThreshold|
|0x94|float|Brightness|
|0x98|float|NoiseBorder1|
|0x9C|float|NoiseBorder2|
|0xA0|float|SideScrollSpeed|
|0xA4|float|UpScrollSpeed|
|0xA8|float|Depth|
|0xAC|uint|MapPartId|
|0xB0|uint|NameOffset|
|0xB4|ushort|MeshIndex|
|0xB6|byte|RenderModeShaderDeclarationValue|
|0xB7|byte|NoiseModeShaderDeclarationValue|
|0xB8|uint||Always 0
|0xBC|uint||Always 0
|0xC0|uint||Always 0
|0xC4|uint||Always 0
|0xC8|uint||Always 0
|0xCC|uint||Always 0

## CloudMesh
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|GeometryIndex|
|0x2|ushort|IndicesCount|
|0x4|uint|IndicesStart|

## CloudGeometryData
Offsets from [CloudModelPack](#cloudmodelpack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|BuffersOffset|[CloudGeometryBuffer\[\]](#cloudgeometrybuffer)
|0x4|uint|BuffersCount|
|0x8|uint|RawDataOffset|byte[]
|0xC|uint|RawDataSize|

## CloudGeometryBuffer
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VertexDataOffset|offset into [CloudGeometryData](#cloudgeometrydata)::RawData
|0x4|uint|VertexDataSize|
|0x8|uint|IndexDataOffset|offset into [CloudGeometryData](#cloudgeometrydata)::RawData
|0xC|uint|IndexDataSize|
