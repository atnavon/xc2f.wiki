## LowDetailChunkHeader
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||Always 0
|0x4|uint||Always 0
|0x8|uint|ModelPackOffset|[ModelPack](https://github.com/atnavon/xc2f/wiki/models#modelpack)
|0xC|uint|MaterialPackOffset|[MaterialPack](https://github.com/atnavon/xc2f/wiki/materials#materialpack)
|0x10|uint|MaterialAnimationPackOffset|[MaterialAnimationPack](https://github.com/atnavon/xc2f/wiki/materials#materialanimationpack)
|0x14|uint||Always 0
|0x18|uint|GeometryPackOffset|[GeometryPack](https://github.com/atnavon/xc2f/wiki/geometry#geometrypack)
|0x1C|uint|TexturePackOffset|[TexturePack](https://github.com/atnavon/xc2f/wiki/textures#texturepack)
|0x20|uint|ShaderPackOffset|[ShaderPack](https://github.com/atnavon/xc2f/wiki/shaders#shaderpack)
|0x24|uint|ModelToBasePartIndicesOffset|ushort[]
|0x28|uint|ModelToBasePartIndicesCount|
|0x2C|uint|BasePartCount|
