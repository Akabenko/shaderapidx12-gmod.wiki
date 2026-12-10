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
`shaderapidx12` based on Source SDK 2013 and [LUX shaders](https://developer.valvesoftware.com/wiki/LUX) and on ported shaders from other games.
| Shader | Description |
|---|---|
| [PBR (Strata shader)](https://developer.valvesoftware.com/wiki/PBR_(Strata_shader)) | More info on [Strata Source wiki](https://wiki.stratasource.org/material/reference/PBR). |
|[Lightmapped_4WayBlend](https://developer.valvesoftware.com/wiki/Lightmapped_4WayBlend)|With 4 bumpmap support.|

## CSM
shaderapidx12 support [Env_cascade_light](https://developer.valvesoftware.com/wiki/Env_cascade_light) as CS:GO/INS2 style `cl_csm_enabled 1`. And require the alpha of lightmaps.
You can compile the map with alpha of lightmap, using [VRAD++ by ficool2](https://ficool2.github.io/HammerPlusPlus-Website/tools.html), using `-lightmapformat rgbeastyle3 -propalpha`. The final command line for VRAD++:
```
-final -both -StaticPropPolys -StaticPropLighting -lightmapformat rgbeastyle3 -propalpha -textureshadows -noskyboxrecurse
```
| -lightmapformat | Description |
|---|---|
| rgbea | plus alpha |
| rgbea3 | plus alpha per bump |
| rgbeastyle3 | plus alpha per bump per style |

[CompilePal](https://github.com/ruarai/CompilePal/releases) or [CompilePal++](https://github.com/riggs9162/CompilePal) might come in handy for convenience.

### List of the games with Alpha lightmap support.
You can mount this games:
- [Counter-Strike:Global Offensive](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive)
- [Insurgency](https://developer.valvesoftware.com/wiki/Insurgency)
- [Day of Infamy](https://developer.valvesoftware.com/wiki/Day_of_Infamy)
- [Black Mesa](https://developer.valvesoftware.com/wiki/Black_Mesa_(Source))
- [Military Conflict: Vietnam](https://developer.valvesoftware.com/wiki/Military_Conflict:_Vietnam)
- [Blade Symphony](https://store.steampowered.com/app/225600/Blade_Symphony/)
- [Tactical Intervention](https://developer.valvesoftware.com/wiki/Tactical_Intervention) (Download [Tactical Intervention Revived](https://github.com/vingard/Tactical-Intervention-Revived?tab=readme-ov-file#how-to-install)) **require 22th hex patch**.
- ~~[Counter-Strike Online 2](https://developer.valvesoftware.com/wiki/Counter-Strike_Online_2)~~ ([Unofficial CSO2](https://github.com/lateleite/cso2-launcher)) - 100 [bsp format](https://developer.valvesoftware.com/wiki/BSP_(Source)) is not supported by Gmod.
## Command line options
|Command|Description|
|-----|-----|
|`-shaderapi`|Allow to load graphical Api.|
|`-no_texture_stream` |Disable texture streaming.|
|`-rubikon`|Allow to use Rubikon physic from TF2. (U can get dll from TF2 bin win64.)|
## LUA
[render.GetDXLevel](https://wiki.facepunch.com/gmod/render.GetDXLevel) allow to get actual DirectX level of the client. shaderapidx12 output level `120`.
### Example of DirectX level check on CLIENT:
```lua
local dxlevel = render.GetDXLevel()
local dx12 = dxlevel >= 120 and dxlevel <= 122
local my_screenspace_mat = dx12 and Material("pp/ssao_dx12") or Material("pp/ssao_dx9")
```


