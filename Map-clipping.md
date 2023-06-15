## ClipPlanePack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|PlanesOffset|
|0x4|uint|PlaneInfosOffset|
|0x8|uint|PlanesCount|

## ClipPlane
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|float3|BoundsCenter|
|0xC|float|BoundsRadius|
|0x10|float3|PlaneNormal|
|0x1C|float|PlaneDistance|
|0x20|float3|WidthPlaneNormal|
|0x2C|float|WidthPlaneDistance|
|0x30|float3|HeightPlaneNormal|
|0x3C|float|HeightPlaneDistance|

## ClipPlaneInfo
Offsets from [ClipPlanePack](#ClipPlanePack)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint||Always 0
|0x4|uint|NameOffset|char[]
|0x8|float|MaxViewDistance|
|0xC|uint|MapPartId|
|0x10|float3|Rotation|
|0x1C|float|MinViewDistance|
|0x20|uint||Always 0
|0x24|uint||Always 0
|0x28|uint||Always 0

## ClipVolumePack
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|Magic|'LCMD'
|0x4|uint|Version|10112
|0x8|uint|VolumesCount|
|0xC|uint|VolumesOffset|
|0x10|uint|BoxShapesCount|
|0x14|uint|BoxShapesOffset|
|0x18|uint|SphereShapesCount|
|0x1C|uint|SpheresShapesOffset|
|0x20|uint|CylinderShapesCount|
|0x24|uint|CylinderShapesOffset|
|0x28|uint|UnrotatedBoxShapesCount|
|0x2C|uint|UnrotatedBoxShapesOffset|
|0x30|uint|UnrotatedCylinderShapesCount|
|0x34|uint|UnrotatedCylinderShapesOffset|
|0x38|uint|NodesCount|
|0x3C|uint|NodesOffset|
|0x40|uint||
|0x44|uint||
|0x48|uint||
|0x4C|uint|GroupsCount|
|0x50|uint|GroupsOffset|
|0x54|uint|IncludeNodesCount|
|0x58|uint|IncludeNodesOffset|
|0x5C|uint|ExcludeNodesCount|
|0x60|uint|ExcludeNodesOffset|

## ClipGroupData
Offsets from parent of [ClipGroupData](#ClipGroupData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|GroupsOffset|[ClipGroup\[\]](#ClipGroup)
|0x4|uint|GroupsCount|

## ClipGroup
Offsets from parent of [ClipGroupData](#ClipGroupData)
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|uint|ItemsOffset|[ClipGroupItem\[\]](#ClipGroupItem)
|0x4|uint|ItemsCount|

## ClipGroupItem
|Offset|Type|Name|Notes|
|-|-|-|-|
|0x0|ushort|ClipVolumeGroupIndex|
|0x2|ushort|Type|
|0x4|ushort|Priority|
|0x6|ushort||Always 0
