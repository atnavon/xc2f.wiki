## GeometryPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VertexBuffersOffset|[VertexBuffer\[\]](#vertexbuffer)
|0x4|uint|VertexBuffersCount|
|0x8|uint|IndexBuffersOffset|[IndexBuffer\[\]](#indexbuffer)
|0xC|uint|IndexBuffersCount|
|0x10|ushort[5]|WeightVertexBufferIndices|
|0x1C|uint|VertexBufferExtInfosOffset|[VertexBufferExtInfo\[\]](#vertexbufferextinfo)
|0x20|uint|ToonOutlineBuffersOffset|[ToonOutlineBuffer\[\]](#toonoutlinebuffer)
|0x24|uint|ToonOutlineBuffersCount|
|0x28|uint|MorphDataOffset|[MorphData](#morphdata)
|0x2C|uint|RawDataSize|
|0x30|uint|RawDataOffset|byte[]
|0x34|uint|ParticleMeshDataOffset|[ParticleMeshData](#particlemeshdata)
|0x38|uint|WeightDataOffset|[WeightData](#weightdata)

## VertexBuffer
Offsets from [GeometryPack](#geometrypack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VerticesOffset|offset into [GeometryPack](#geometrypack)::RawData
|0x4|uint|VerticesCount|
|0x8|uint|VerticesStride|
|0xC|uint|InputsOffset|[VertexInput\[\]](#vertexinput)
|0x10|uint|InputsCount|
|0x14|uint||Always 0
|0x18|uint||Always 0
|0x1C|uint||Always 0

## VertexInput
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|Type|
|0x2|ushort|Size|

## IndexBuffer
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|IndicesOffset|offset into [GeometryPack](#geometrypack)::RawData
|0x4|uint|IndicesCount|
|0x8|ushort|Primitive|[IndexPrimitive](#indexprimitive)
|0xA|ushort|Format|[IndexFormat](#indexformat)
|0xC|uint||Always 0
|0x10|uint||Always 0

## IndexPrimitive
|Value|Name|Notes|
|-|-|-|
|0|Triangles||
|1|Quads||
|2|TriangleStrip||

## IndexFormat
|Value|Name|Notes|
|-|-|-|
|0|Int16||
|0|Int32||

## ToonOutlineBuffer
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VerticesOffset|offset into [GeometryPack](#geometrypack)::RawData
|0x4|uint|VerticesCount|
|0x8|uint|VerticesStride|
|0xC|uint||Always 0

## VertexBufferExtInfo
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|Flags|
|0x2|ushort|ToonOutlineBufferIndex|
|0x4|ushort|MorphBuffersStartIndex|
|0x6|ushort|MorphBuffersCount|
|0x8|uint||Always 0

## MorphData
Offsets from [GeometryPack](#geometrypack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsCount|
|0x4|uint|GroupsOffset|[MorphGroup\[\]](#morphgroup)
|0x8|uint|BuffersCount|
|0xC|uint|BuffersOffset|[MorphBuffer\[\]](#morphbuffer)

## MorphGroup
Offsets from [GeometryPack](#geometrypack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VertexBufferIndex|
|0x4|uint|MorphBuffersStartIndex|
|0x8|uint|ParamIndicesCount|
|0xC|uint|ParamIndicesOffset|ushort[]
|0x10|byte|NormalsShaderDeclarationValue|
|0x11|byte||Always 0
|0x12|byte||Always 0
|0x13|byte||Always 0

## MorphBuffer
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VerticesOffset|offset into [GeometryPack](#geometrypack)::RawData
|0x4|uint|VerticesCount|
|0x8|uint|VerticesStride|
|0xC|ushort||Always 0
|0xE|ushort|Flags|[MorphBufferFlags](#morphbufferflags)

## MorphBufferFlags
|Value|Name|Notes|
|-|-|-|
|0x1|BlendTargetBuffer||
|0x2|DefaultBuffer||
|0x4|ParamBuffer||

## ParticleMeshData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||Always 1
|0x4|uint|VerticesOffset|offset into [GeometryPack](#geometrypack)::RawData
|0x8|uint|VerticesSize|
|0xC|uint|UniformsOffset|offset into [GeometryPack](#geometrypack)::RawData
|0x10|uint|UniformsSize|
|0x14|uint|VerticesCount|
|0x18|uint|VerticesStride|

## WeightData
Offsets from [GeometryPack](#geometrypack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsCount|
|0x4|uint|GroupsOffset|[WeightGroup\[\]](#weightgroup)
|0x8|ushort|VertexBufferIndex|
|0xA|ushort|LodsCount|
|0xC|uint|LodsOffset|[WeightLod\[\]](#weightlod)

## WeightGroup
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|OutputIndex|
|0x4|uint|InputIndex|
|0x8|uint|PointCount|
|0xC|uint||Always 0
|0x10|uint||Always 0
|0x14|uint||Always 0
|0x18|uint||Always 0
|0x1C|byte|PassIndex|
|0x1D|byte|LodIndex|
|0x1E|byte|WeightCountShaderDeclarationValue|
|0x20|uint||Always 0
|0x24|uint||Always 0

## WeightLod
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort[5]|GroupIndicesPlusOne|
|0xA|ushort||Always 0
|0xC|ushort||Always 0
|0xE|ushort||Always 0
|0x10|ushort||Always 0
