## VMT Fallback
You can use [$fallbackmaterial](https://developer.valvesoftware.com/wiki/$fallbackmaterial) to get VertexLitGeneric on DX9 and PBR shader on DX12.
|Fallback|Decription|
|---|---|
|>=DX120| |
|==DX120| |
|>=DX110|Check from prev shaderapidx11, but still supported.|

<br>First case of usage:
```cpp
VertexLitGeneric
{
	$basetexture "models/my_phong_tex"

	">=DX110"
	{
		$fallbackmaterial "models/my_pbr_mat" // or your LUX_Custom material
	}
}
```
Second case of usage:
```cpp
VertexLitGeneric
{
	$basetexture "models/my_phong_tex"

	">=DX120"
	{
		$tessellation "1"
	}
}
```
## Shaders
`shaderapidx12` based on Aource SDK 2013 and [LUX shaders](https://developer.valvesoftware.com/wiki/LUX) and on ported shaders from other games.
| Shader | Description |
|---|---|
| [PBR (Strata shader)](https://developer.valvesoftware.com/wiki/PBR_(Strata_shader)) | More info on [Strata Source wiki](https://wiki.stratasource.org/material/reference/PBR). |
|[Lightmapped_4WayBlend](https://developer.valvesoftware.com/wiki/Lightmapped_4WayBlend)|With 4 bumpmap support.|
