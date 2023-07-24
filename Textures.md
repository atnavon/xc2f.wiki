## TexturePack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|TexturesCount|
|0x4|uint|TexturesOffset|[Texture\[\]](#texture)

## Texture
Offsets from [TexturePack](#texturepack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||
|0x4|uint|DataSize|
|0x8|uint|DataOffset|ends with [TextureDataFooter](#texturedatafooter)
|0xC|uint|NameOffset|char[]

## TextureDataFooter
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||
|0x4|uint||
|0x8|uint||
|0xC|uint||
|0x10|uint|Size|
|0x14|uint|Alignment|
|0x18|uint|Width|
|0x1C|uint|Height|
|0x20|uint|Depth|
|0x24|uint|Target|
|0x28|uint|Format|
|0x2C|uint|LevelCount|
|0x30|uint|Version|
|0x34|uint|Magic|'LBIM'
