## BaseChunkHeader
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Flags|[BaseChunkFlags](#basechunkflags)
|0x4|uint||Always 0
|0x8|uint||Always 0
|0xC|uint|ModelPackOffset|[ModelPack](https://github.com/atnavon/xc2f/wiki/models#modelpack)
|0x10|uint|MaterialPackOffset|[MaterialPack](https://github.com/atnavon/xc2f/wiki/materials#materialpack)
|0x14|uint|MaterialAnimationPackOffset|[MaterialAnimationPack](https://github.com/atnavon/xc2f/wiki/materials#materialanimationpack)
|0x18|uint|RenderTreeOffset|[BaseChunkRenderTree](#basechunkrendertree)
|0x1C|uint|MapTexturesOffset|[MapTexture\[\]](https://github.com/atnavon/xc2f/wiki/map#maptexture)
|0x20|uint|MapTexturesCount|
|0x24|uint|GeometryPackOffset|[GeometryPack](https://github.com/atnavon/xc2f/wiki/geometry#geometrypack)
|0x28|uint||Always 0
|0x3C|uint|ShaderPackOffset|[ShaderPack](https://github.com/atnavon/xc2f/wiki/shaders#shaderpack)
|0x30|uint|MapTexturePacksOffset|[MapTexturePack\[\]](https://github.com/atnavon/xc2f/wiki/map#maptexturepack)
|0x34|uint|MapTexturePacksCount|
|0x38|uint|PartDataOffset|[BaseChunkPartData](#basechunkpartdata)

## BaseChunkFlags
|Value|Name|Notes|
|-|-|-|
|0x4|NoShadow|

## BaseChunkRenderTree
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ModelsCount|
|0x4|uint|ModelsOffset|[BaseChunkRenderTreeModel\[\]](#basechunkrendertreemodel)
|0x8|uint|NodesCount|
|0xC|uint|NodesOffset|[BaseChunkRenderTreeNode\[\]](#basechunkrendertreenode)
|0x10|uint|ModelIndicesCount|
|0x14|uint|ModelIndicesOffset|ushort[]
|0x18|uint|NodeIndicesCount|
|0x1C|uint|NodeIndicesOffset|ushort[]

## BaseChunkRenderTreeNode
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsCenter|
|0xC|float|BoundsRadius|
|0x10|ushort|ChildNodesStartIndex|
|0x12|ushort|ChildNodesCount|
|0x14|ushort|ModelsStartIndex|
|0x16|ushort|ModelsCount|

## BaseChunkRenderTreeModel
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ModelIndex|
|0x4|uint|LodModelIndex|
|0x8|uint||Always 0
|0xC|float3|BoundsCenter|
|0x18|float3|BoundsExtent|
|0x24|float|BoundsRadius|

## BaseChunkPartData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|PartsOffset|[BaseChunkPart\[\]](#basechunkpart)
|0x4|uint|PartsCount|
|0x8|uint|ModelToPartIndicesOffset|ushort[]
|0xC|uint|ModelToPartIndicesCount|
|0x10|uint|Flags|[BaseChunkPartDataFlags](#basechunkpartdataflags)

## BaseChunkPartDataFlags
|Value|Name|Notes|
|-|-|-|
|0x1|GeometryLod|

## BaseChunkPart
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|uint|BaseGeometryStreamResourceIndex|
|0x1C|uint|LodBaseGeometryStreamResourceIndex|
|0x20|uint||Always 0
