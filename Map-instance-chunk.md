## InstanceChunkHeader
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Flags|[InstanceChunkFlags](#InstanceChunkFlags)
|0x4|uint||Always 0
|0x8|uint||Always 0
|0xC|uint|ModelPackOffset|[ModelPack](https://github.com/atnavon/xc2f/wiki/models#ModelPack)
|0x10|uint|MaterialPackOffset|[MaterialPack](https://github.com/atnavon/xc2f/wiki/materials#MaterialPack)
|0x14|uint|MaterialAnimationPackOffset|[MaterialAnimationPack](https://github.com/atnavon/xc2f/wiki/materials#MaterialAnimationPack)
|0x18|uint|InstancePackOffset|[InstancePack](#InstancePack)
|0x1C|uint|GeometryPackOffset|[GeometryPack](https://github.com/atnavon/xc2f/wiki/geometry#GeometryPack)
|0x20|uint|MapTexturesOffset|[MapTexture\[\]](https://github.com/atnavon/xc2f/wiki/map#MapTexture)
|0x24|uint|MapTexturesCount|
|0x28|uint|MapGeometryPacksOffset|[MapGeometryPack\[\]](https://github.com/atnavon/xc2f/wiki/map#MapGeometryPack)
|0x2C|uint|MapGeometryPacksCount|
|0x30|uint||Always 0
|0x34|uint||Always 0
|0x38|uint|ExtraInstancePackInfosOffset|[ExtraInstancePackInfo\[\]](#ExtraInstancePackInfo)
|0x3C|uint|ExtraInstancePackInfosCount|
|0x40|uint||
|0x44|uint|ShaderPackOffset|[ShaderPack](https://github.com/atnavon/xc2f/wiki/shaders#ShaderPack)
|0x48|uint|MapTexturePacksOffset|[MapTexturePack\[\]](https://github.com/atnavon/xc2f/wiki/map#MapTexturePack)
|0x4C|uint|MapTexturePacksCount|
|0x50|uint|RequireVolumeDataOffset|[InstanceCheckVolumeData](#InstanceCheckVolumeData)
|0x54|uint|StreamingBlockVolumeDataOffset|[InstanceCheckVolumeData](#InstanceCheckVolumeData)

## InstanceChunkFlags
|Offset|Value|Notes|
|-|-|-|
|0x4|NoShadow|

## InstancePack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||Always 0
|0x4|uint|ModelGroupsCount|
|0x8|uint|ModelGroupsOffset|[InstanceModelGroup\[\]](#InstanceModelGroup)
|0xC|uint|ModelLodsCount|
|0x10|uint|ModelLodsOffset|[InstanceModelLod\[\]](#InstanceModelLod)
|0x14|uint|InstancesCount|
|0x18|uint|InstancesOffset|[Instance\[\]](#Instance)
|0x1C|uint|LinkedModelRenderTreeNodeIndicesCount|
|0x20|uint|LinkedModelRenderTreeNodeIndicesOffset|ushort[]
|0x24|uint|RenderTreeNodesCount|
|0x28|uint|RenderTreeNodesOffset|[InstanceRenderTreeNode\[\]](#InstanceRenderTreeNode)
|0x2C|uint|RenderTreeRootNodesCount|
|0x30|uint||Always 0
|0x34|uint||Always 0
|0x38|uint|LinkedModelsOffset|[InstanceLinkedModel\[\]](#InstanceLinkedModel)
|0x3C|uint|LinkedModelsCount|
|0x40|uint||Always 0
|0x44|uint|AnimatedPartsStartIndex|
|0x48|uint|AnimatedPartsCount|
|0x4C|uint|StreamingTreeOffset|[InstanceStreamingTree](#InstanceStreamingTree)
|0x50|uint||Always 0
|0x54|uint|ClipGroupDataOffset|[ClipGroupData](https://github.com/atnavon/xc2f/wiki/map-clipping#ClipGroupData)
|0x58|uint|InstanceAnimatedPartsStartIndex|
|0x5C|uint|InstanceAnimatedPartsCount|
|0x60|uint|StaticPartsStartIndex|
|0x64|uint|StaticPartsCount|

## ExtraInstancePack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|InstancesCount|
|0x4|uint|InstancesOffset|[Instance\[\]](#Instance)
|0x8|uint|LinkedModelRenderTreeNodeIndicesCount|
|0xC|uint|LinkedModelRenderTreeNodeIndicesOffset|ushort[]
|0x10|uint|RenderTreeNodesCount|
|0x14|uint|RenderTreeNodesOffset|[InstanceRenderTreeNode\[\]](#InstanceRenderTreeNode)
|0x18|uint|RenderTreeRootNodesCount|
|0x1C|uint||Always 0
|0x20|uint||Always 0
|0x24|uint|AnimatedPartsStartIndex|
|0x28|uint|AnimatedPartsCount|
|0x2C|uint|StreamingTreeOffset|[InstanceStreamingTree](#InstanceStreamingTree)
|0x30|uint||Always 0
|0x34|uint|ClipGroupDataOffset|[ClipGroupData](https://github.com/atnavon/xc2f/wiki/map-clipping#ClipGroupData)
|0x38|uint|InstanceAnimatedPartsStartIndex|
|0x3C|uint|InstanceAnimatedPartsCount|
|0x40|uint|StaticPartsStartIndex|
|0x44|uint|StaticPartsCount|

## ExtraInstancePackInfo
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ExtraInstancePackStreamResourceIndex|
|0x4|uint|InstanceStartIndex|
|0x8|float3|BoundsMax|
|0x14|float3|BoundsMin|

## InstanceModelGroup
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|LodsStartIndex|
|0x4|uint|LodsCount|

## InstanceModelLod
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|BoundsRadius|
|0x4|float|ViewDistance|
|0x8|uint|ModelIndex|

## InstanceLinkedModel
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|MapGeometryPacksOffset|[MapGeometryPack\[\]](https://github.com/atnavon/xc2f/wiki/map#MapGeometryPack)
|0x4|uint|MapGeometryPacksCount|
|0x8|uint||
|0xC|uint||

## Instance
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x4|WorldMatrix|
|0x40|float3|ShadowPosition|
|0x4C|uint|BoundsRadius|
|0x50|float3|BoundsCenter|
|0x5C|uint|ModelGroupIndex|
|0x60|ushort||Always 0
|0x62|ushort|MapPartId|
|0x64|ushort||Always 0
|0x66|ushort|ClipGroupIndexPlusOne|
|0x68|uint||Always 0
|0x6C|uint||Always 0

## InstanceRenderTreeNode
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|floa3|BoundsCenter|
|0xC|float|BoundsRadius|
|0x10|float|ViewDistanceSqr|
|0x14|uint|ChildNodeIndicesOffset|ushort[]
|0x18|uint|InstanceIndicesOffset|uint[]
|0x1C|ushort|ChildNodeIndicesCount|
|0x1E|ushort|InstanceIndicesCount|

## InstanceStreamingTree
Offsets from [InstancePack](#InstancePack) or [ExtraInstancePack](#ExtraInstancePack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|MapGeometryPacksOffset|[MapGeometryPack\[\]](https://github.com/atnavon/xc2f/wiki/map#MapGeometryPack)
|0x4|uint|MapGeometryPacksCount|
|0x8|uint|MapTexturesOffset|[MapTexture\[\]](https://github.com/atnavon/xc2f/wiki/map#MapTexture)
|0xC|uint|MapTexturesCount|
|0x10|uint|NodesOffset|[InstanceStreamingTreeNode\[\]](#InstanceStreamingTreeNode)
|0x14|uint|NodesCount|
|0x18|uint|RootNodesCount|

## InstanceStreamingTreeNode
Offsets from [InstancePack](#InstancePack) or [ExtraInstancePack](#ExtraInstancePack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsCenter|
|0xC|uint|ChildNodeIndicesOffset|ushort[]
|0x10|float3|BoundsExtent|
|0x1C|uint|MapGeometryPackIndicesOffset|ushort[]
|0x20|uint|MapTextureIndicesOffset|ushort[]
|0x24|ushort|ChildNodeIndicesCount|
|0x26|ushort|MapGeometryPackIndicesCount|
|0x28|ushort|MapTextureIndicesCount|
|0x2A|ushort|Flags|[InstanceStreamingTreeNodeFlags](#InstanceStreamingTreeNodeFlags)
|0x2C|uint||Always 0

## InstanceStreamingTreeNodeFlags
|Value|Name|Notes|
|-|-|-|
|0x1|Texture||
|0x2|Geometry||
|0x8|ChildNodes||

## InstanceCheckVolumeData
Offsets from [InstanceChunkHeader](#InstanceChunkHeader)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|VolumesCount|
|0x4|uint|VolumesOffset|[InstanceCheckVolume\[\]](#InstanceCheckVolume)

## InstanceCheckVolume
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float4x3|RotationMatrix|
|0x30|float3|BoundsCenter|
|0x3C|uint|MapPartId|
|0x40|float3|BoundsExtent|
|0x4C|uint|VolumeId|
