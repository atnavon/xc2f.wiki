## StreamingFile
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint32|Magic|'MSRD'
|0x4|uint32|Version|10001
|0x8|uint32|DataSize|
|0xC|uint32|DataOffset|[StreamingPack](#streamingpack) or [StreamingPack_LEGACY](#streamingpack_legacy)

## StreamingPack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint32|Version|0x1001
|0x4|uint32|Flags|[StreamingPackFlags](#streamingpackflags)
|0x8|uint16|ResourcesCount|
|0xC|uint32|ResourcesOffset|[StreamingResource\[\]](#streamingresource)
|0x0|uint32|DataBlocksCount|
|0x4|uint32|DataBlocksOffset|[StreamingDataBlock\[\]](#streamingdatablock)
|0x8|uint32|GeometryPackResourceIndex|
|0xC|uint32|ShaderPackResourceIndex|
|0x0|uint32|LowResTexturePackResourceIndex|
|0x4|uint32|MiscBlockIndex|
|0x8|uint32|TexturesBlockIndex|
|0xC|uint32|FirstTextureResourceIndex|
|0x0|uint32|TextureResourcesCount|
|0x4|uint32|TextureIndicesCount|
|0x8|uint32|TextureIndicesOffset|uint16[]
|0xC|uint32|TexturePackOffset|[TexturePack](https://github.com/atnavon/xc2f/wiki/textures#texturepack)

## StreamingPackFlags
|Value|Name|Notes|
|-|-|-|
|0x1|GeometryPack||
|0x2|ShaderPack||
|0x4|LowResTexturePack||
|0x8|Textures||

## StreamingDataBlock
Offsets from [StreamingFile](#streamingfile)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint32|CompressedDataSize|
|0x4|uint32|UncompressedDataSize|
|0x8|uint32|DataOffset|

## StreamingResource
Offsets from data block
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint32|DataOffset|
|0x4|uint32|DataSize|
|0x8|uint16|TextureHighResMipBlockIndex|
|0xA|uint16|Type|[StreamingResourceType](#streamingresourcetype)
|0xC|uint32||Always 0
|0x10|uint32||Always 0

## StreamingResourceType
|Value|Name|Notes|
|-|-|-|
|0|GeometryPack||
|1|ShaderPack||
|2|LowResTexturePack||
|3|Texture||

## StreamingPack_LEGACY
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint32|Version|0
|0x4|uint32|Flags|
|0x8|uint32|MidResTexturePackOffset|[TexturePack](https://github.com/atnavon/xc2f/wiki/textures#texturepack)
|0xC|uint32|HighResTexturePackOffset|[TexturePack](https://github.com/atnavon/xc2f/wiki/textures#texturepack)
|0x10|uint32|MidResTextureIndicesOffset|uint16[]
|0x14|uint32|HighResTextureIndicesOffset|uint16[]
|0x18|uint32|MidResDataOffset|
|0x1C|uint32|HighResDataOffset|
|0x20|uint32|MidResDataCompressedSize|
|0x24|uint32|HighResDataCompressedSize|
|0x28|uint32|MidResDataUncompressedSize|
|0x2C|uint32|HighResDataUncompressedSize|
