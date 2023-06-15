## BaseChunkHeader
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Flags|[BaseChunkFlags](#BaseChunkFlags)
|0x4|uint||Always 0
|0x8|uint||Always 0
|0xC|uint|ModelPackOffset|[ModelPack](https://github.com/atnavon/xc2f/wiki/models#ModelPack)
|0x10|uint|MaterialPackOffset|[MaterialPack](https://github.com/atnavon/xc2f/wiki/materials#MaterialPack)
|0x14|uint|MaterialAnimationPackOffset|[MaterialAnimationPack](https://github.com/atnavon/xc2f/wiki/materials#MaterialAnimationPack)
|0x18|uint|RenderTreeOffset|[BaseChunkRenderTree](#BaseChunkRenderTree)
|0x1C|uint|MapTexturesOffset|[MapTexture\[\]](https://github.com/atnavon/xc2f/wiki/map#MapTexture)
|0x20|uint|MapTexturesCount|
|0x24|uint|GeometryPackOffset|[GeometryPack](https://github.com/atnavon/xc2f/wiki/geometry#GeometryPack)
|0x28|uint||Always 0
|0x3C|uint|ShaderPackOffset|[ShaderPack](https://github.com/atnavon/xc2f/wiki/shaders#ShaderPack)
|0x30|uint|MapTexturePacksOffset|[MapTexturePack\[\]](https://github.com/atnavon/xc2f/wiki/map#MapTexturePack)
|0x34|uint|MapTexturePacksCount|
|0x38|uint|PartDataOffset|[BaseChunkPartData](#BaseChunkPartData)

## BaseChunkFlags
|Offset|Value|Notes|
|-|-|-|
|0x4|NoShadow|

## BaseChunkRenderTree
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ModelsCount|
|0x4|uint|ModelsOffset|[BaseChunkRenderTreeModel\[\]](#BaseChunkRenderTreeModel)
|0x8|uint|NodesCount|
|0xC|uint|NodesOffset|[BaseChunkRenderTreeNode\[\]](#BaseChunkRenderTreeNode)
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
|0x0|uint|PartsOffset|[BaseChunkPart\[\]](#BaseChunkPart)
|0x4|uint|PartsCount|
|0x8|uint|ModelToPartIndicesOffset|ushort[]
|0xC|uint|ModelToPartIndicesCount|
|0x10|uint|Flags|[BaseChunkPartDataFlags](#BaseChunkPartDataFlags)

## BaseChunkPartDataFlags
|Offset|Value|Notes|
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