## MapHeader
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'MSMD'
|0x4|uint|Version|10112
|0x8|uint||always 0
|0xC|uint||always 0
|0x10|uint||always 0
|0x14|uint||always 0
|0x18|uint|BaseChunkStreamResourcesCount|
|0x1C|uint|BaseChunkStreamResourcesOffset|[MapBaseChunkStreamResource\[\]](#MapBaseChunkStreamResource)
|0x20|uint|InstanceChunkStreamResourcesCount|
|0x24|uint|InstanceChunkStreamResourcesOffset|[MapInstanceChunkStreamResource\[\]](#MapInstanceChunkStreamResource)
|0x28|uint|CollisionChunkStreamResourcesCount|
|0x2C|uint|CollisionChunkStreamResourcesOffset|
|0x30|uint|BackgroundChunkStreamResourcesCount|
|0x34|uint|BackgroundChunkStreamResourcesOffset|[MapBackgroundChunkStreamResource\[\]](#MapBackgroundChunkStreamResource)
|0x38|uint|StreamingDataInfoOffset|[MapStreamingDataInfo](#MapStreamingDataInfo)
|0x3C|uint|StreamingFileNameOffset|char[], offset from string table
|0x40|uint|EffectDataOffset|[MapEffectData](#MapEffectData)
|0x44|uint||always 0
|0x48|uint||always 0
|0x4C|uint||always 0
|0x50|uint|GeometryPackStreamResourcesCount|
|0x54|uint|GeometryPackStreamResourcesOffset|[MapGeometryPackStreamResource\[\]](#MapGeometryPackStreamResource)
|0x58|uint|TextureStreamResourcesCount|
|0x5C|uint|TextureStreamResourcesOffset|[MapTextureStreamResource\[\]](#MapTextureStreamResource)
|0x60|uint|StringTableOffset|char[]
|0x64|uint|FoliageChunkStreamResourcesCount|
|0x68|uint|FoliageChunkStreamResourcesOffset|[MapFoliageChunkStreamResource\[\]](#MapFoliageChunkStreamResource)
|0x6C|uint|ExtraInstancePackStreamResourcesCount|
|0x70|uint|ExtraInstancePackStreamResourcesOffset|[MapExtraInstancePackStreamResource\[\]](#MapExtraInstancePackStreamResource)
|0x74|uint|FoliageExtraInstancePackStreamResourcesCount|
|0x78|uint|FoliageExtraInstancePackStreamResourcesOffset|[MapFoliageExtraInstancePackStreamResource\[\]](#MapFoliageExtraInstancePackStreamResource)
|0x7C|uint|ChildModelDataOffset|[MapChildModelData](#MapChildModelData)
|0x80|uint|CoverDataOffset|[MapCoverData](#MapCoverData)
|0x84|uint|LightPackOffset|[LightPack](https://github.com/atnavon/xc2f/wiki/lighting#LightPack)
|0x88|uint|LightPackStreamResourcesCount|
|0x8C|uint|LightPackStreamResourcesOffset|[MapLightPackStreamResource\[\]](#MapLightPackStreamResource)
|0x90|uint|TexturePackStreamResourcesCount|
|0x94|uint|TexturePackStreamResourcesOffset|[MapTexturePackStreamResource\[\]](#MapTexturePackStreamResource)
|0x98|uint||
|0x9C|uint||
|0xA0|uint||
|0xA4|uint||
|0xA8|uint|ClipVolumePackOffset|[ClipVolumePack](https://github.com/atnavon/xc2f/wiki/map-clipping#ClipVolumePack)
|0xAC|uint||
|0xB0|uint|PartDataOffset|[MapPartData](https://github.com/atnavon/xc2f/wiki/map-parts#MapPartData)
|0xB4|uint||always 0
|0xB8|uint|LowDetailChunkStreamResourcesCount|
|0xBC|uint|LowDetailChunkStreamResourcesOffset|[MapLowDetailChunkStreamResource\[\]](#MapLowDetailChunkStreamResource)
|0xC0|uint|Flags|
|0xC4|uint|FoliageExtraPoliPackStreamResourcesCount|
|0xC8|uint|FoliageExtraPoliPackStreamResourcesOffset|[MapFoliageExtraPoliPackStreamResource\[\]](#MapFoliageExtraPoliPackStreamResource)
|0xCC|uint|BaseGeometryPackStreamResourcesCount|
|0xD0|uint|BaseGeometryPackStreamResourcesOffset|[MapGeometryPackStreamResource\[\]](#MapGeometryPackStreamResource)
|0xD4|uint|EnvironmentDataOffset|[EnvironmentPack](https://github.com/atnavon/xc2f/wiki/map-environment#EnvironmentPack) if Flags & 0x2, otherwise [MapEnvironmentData](#MapEnvironmentData)
|0xD8|uint||always 0
|0xDC|uint||always 0
|0xE0|uint||
|0xE4|uint|IBLDataOffset|[MapIBLData](#MapIBLData)
|0xE8|uint|CloudModelPackOffset|[CloudModelPack](https://github.com/atnavon/xc2f/wiki/map-clouds#CloudModelPack)
|0xEC|uint||
|0xF0|uint|ClipPlanePackOffset|[ClipPlanePack](https://github.com/atnavon/xc2f/wiki/map-clipping#ClipPlanePack)

## MapStreamingDataInfo
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|CompressedSize|compressed size of all streaming data (.wismda)
|0x4|uint||
|0x8|uint|UncompressedSize|uncompressed size of all streaming data (.wismda)
|0xC|uint|StreamingBufferSize|size of the runtime memory buffer to stream chunks of data

## MapBaseChunkStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|float3|BoundsCenter|
|0x24|ushort|MapPartId|
|0x28|uint|Flags
|0x2C|uint||always 0
|0x30|float|BoundsRadius|
|0x34|uint|DataOffset|[BaseChunkHeader](https://github.com/atnavon/xc2f/wiki/map-base-chunk#BaseChunkHeader)
|0x38|uint|DataSize|
|0x3C|uint||always 0
|0x40|uint||always 0
|0x44|uint||always 0
|0x48|uint||always 0

## MapInstanceChunkStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|float3|BoundsCenter|
|0x24|ushort|MapPartId|
|0x28|uint||always 0
|0x2C|uint||always 0
|0x30|float|StreamingDistance|
|0x34|uint|DataOffset|[InstanceChunkHeader](https://github.com/atnavon/xc2f/wiki/map-instance-chunk#InstanceChunkHeader)
|0x38|uint|DataSize|
|0x3C|ushort||always 0
|0x3E|ushort|Flags|

## MapBackgroundChunkStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|float3|BoundsCenter|
|0x24|uint||always 0
|0x28|uint||always 0
|0x2C|uint||always 0
|0x30|float|BoundsRadius|
|0x34|uint|DataOffset|[BackgroundChunkHeader](https://github.com/atnavon/xc2f/wiki/map-background-chunk#BackgroundChunkHeader)
|0x38|uint|DataSize|

## MapFoliageChunkStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|float3|BoundsCenter|
|0x24|ushort|MapPartId|
|0x28|uint|Flags
|0x2C|uint||always 0
|0x30|float|BoundsRadius|
|0x34|uint|DataOffset|[FoliageChunkHeader](https://github.com/atnavon/xc2f/wiki/map-foliage-chunk#FoliageChunkHeader)
|0x38|uint|DataSize|

## MapLightPackStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|uint|DataOffset|[LightPack](https://github.com/atnavon/xc2f/wiki/lighting#LightPack)
|0x1C|uint|DataSize|
|0x20|ushort|MapPartId|
|0x24|uint||always 0
|0x28|uint||always 0
|0x2C|uint||always 0
|0x30|uint||always 0
|0x34|uint||always 0

## MapLowDetailChunkStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsMax|
|0xC|float3|BoundsMin|
|0x18|float3|BoundsCenter|
|0x24|float|BoundsRadius|
|0x28|uint|DataOffset|[LowDetailChunkHeader](https://github.com/atnavon/xc2f/wiki/map-low-detail-chunk#LowDetailChunkHeader)
|0x2C|uint|DataSize|
|0x30|ushort|MapPartId|
|0x32|ushort|ParentBaseChunkIndex|
|0x34|uint||always 0
|0x38|uint||always 0
|0x3C|uint||always 0
|0x40|uint||always 0
|0x44|uint||always 0

## MapGeometryPackStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|[GeometryPack](https://github.com/atnavon/xc2f/wiki/geometry#GeometryPack)
|0x4|uint|DataSize|

## MapTextureStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|ends with [TextureDataFooter](https://github.com/atnavon/xc2f/wiki/textures#TextureDataFooter)
|0x4|uint|DataSize|
|0x8|uint|FirstMipDataOffset|
|0xC|uint|FirstMipDataSize|
|0x10|uint|Flags|

## MapTexturePackStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|[TexturePack](https://github.com/atnavon/xc2f/wiki/textures#TexturePack)
|0x4|uint|DataSize|

## MapExtraInstancePackStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|[ExtraInstancePack](https://github.com/atnavon/xc2f/wiki/map-instance-chunk#ExtraInstancePack)
|0x4|uint|DataSize|

## MapFoliageExtraInstancePackStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|
|0x4|uint|DataSize|

## MapFoliageExtraPoliPackStreamResource
Offsets from start of .wismda file
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|
|0x4|uint|DataSize|

## MapGeometryPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|GeometryPackStreamResourceIndex|

## MapTexture
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|TexturePackTextureIndex|Flags & 0x1
|0x2|ushort|TexturePackStreamResourceIndex|Flags & 0x1
|0x4|ushort|TextureStreamResourceIndex|Flags & 0x2
|0x6|ushort|Flags

## MapTexturePack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|TexturePackStreamResourceIndex|

## MapIBLData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ItemsCount|
|0x4|uint|ItemsOffset|[MapIBL](#MapIBL)

## MapIBL
Offsets from [MapIBLData](#MapIBLData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|MapPartId|
|0x4|uint|NameOffset|char[]
|0x8|uint|GlobalIBLPackOffset|[GlobalIBLPack](https://github.com/atnavon/xc2f/wiki/lighting#GlobalIBLPack)
|0xC|uint|GlobalIBLPackSize|
|0x10|uint|LocalIBLPackOffset|[LightPack](https://github.com/atnavon/xc2f/wiki/lighting#LightPack)
|0x14|uint|LocalIBLPackSize|
|0x18|uint||always 0
|0x1C|uint||always 0
|0x20|uint||always 0
|0x24|uint||always 0

## MapEffectData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|EffectsCount|
|0x4|uint|EffectsOffset|[MapEffect\[\]](#MapEffect)
|0x8|uint|Version|

## MapEffect
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|NameOffset|char[]
|0x4|uint|EffectNameOffset|char[]
|0x8|float|Range|
|0xC|uint|InstancesCount|
|0x10|uint|InstanceMatricesOffset|float4x4[]
|0x14|float|FadeInStartDistance|
|0x18|float|FadeInEndDistance|
|0x1C|float|FadeOutStartDistance|
|0x20|float|FadeOutEndDistance|
|0x24|uint|InstanceMapPartIdsOffset|ushort[]
|0x28|uint||Always 0
|0x2C|uint||Always 0
|0x30|uint||Always 0
|0x34|uint||Always 0
|0x38|uint||Always 0
|0x3C|uint||Always 0

## MapChildModelData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ModelsOffset|[MapChildModel\[\]](#MapChildModel)
|0x4|uint|ModelsCount|
|0x8|uint|InstancesCount|
|0xC|uint|MatricesOffset|float4x4[]
|0x10|uint|InstancesOffset|[MapChildModelInstance\[\]](#MapChildModelInstance)

## MapChildModel
Offsets from [MapChildModelData](#MapChildModelData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|DataOffset|
|0x4|uint|StreamingFileNameOffset|char[]
|0x8|uint|InstancesStartIndex|
|0xC|uint|InstancesCount|
|0x10|float|CullDistance|
|0x14|uint||Always 0
|0x18|uint||Always 0

## MapChildModelInstance
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Flags|
|0x4|uint|MapPartId1|
|0x8|uint|MapPartId2|

## MapCoverData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|RegionsCount|
|0x4|uint|RegionsOffset|[MapCoverRegion\[\]](#MapCoverRegion)

## MapCoverRegion
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float|LightRange|
|0x4|float|LightDistance|
|0x8|float3|BoundsMax|
|0x18|float3|BoundsMin|
|0x20|float|DepthBias|
|0x24|uint||Always 0
|0x28|uint||Always 0
|0x2C|uint||Always 0

## MapEnvironmentData
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'CEMS'
|0x4|uint|Version|0x1001
|0x8|uint|ResourcesCount|
|0xC|uint|ResourcesOffset|[MapEnvironmentResource\[\]](#MapEnvironmentResource)

## MapEnvironmentResource
Offsets from [MapEnvironmentData](#MapEnvironmentData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||Always 0
|0x4|uint|EnvironmentPackOffset|[EnvironmentPack](https://github.com/atnavon/xc2f/wiki/map-environment#EnvironmentPack)

