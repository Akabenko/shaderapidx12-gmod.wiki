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
### Fallbacks of shaders
Some shaders have not been ported and use fallbacks:
| Shader | Fallback to |
|---|---|
| [SurfaceGGX](https://developer.valvesoftware.com/wiki/SurfaceGGX) | [VertexLitGeneric](https://developer.valvesoftware.com/wiki/VertexLitGeneric) |
| [WorldGGX](https://developer.valvesoftware.com/wiki/WorldGGX) | [WorldVertexTransition](https://developer.valvesoftware.com/wiki/WorldVertexTransition) |
| [Infected](https://developer.valvesoftware.com/wiki/Infected_(shader)) | [VertexLitGeneric](https://developer.valvesoftware.com/wiki/VertexLitGeneric) |
## CSM
shaderapidx12 support [Env_cascade_light](https://developer.valvesoftware.com/wiki/Env_cascade_light) from [shaderapidx12.fgd](https://github.com/Akabenko/shaderapidx12-gmod/blob/main/bin/win64/shaderapidx12.fgd#L5) as CS:GO/INS2 style `cl_csm_enabled 1`. And require the alpha of lightmaps.
You can compile the map with alpha of lightmap, using [VRAD++ by ficool2](https://ficool2.github.io/HammerPlusPlus-Website/tools.html), using `-lightmapformat rgbeastyle3 -propalpha`. The final command line for VRAD++:
```
-game $gamedir $path$file -final -both -StaticPropPolys -StaticPropLighting -lightmapformat rgbeastyle3 -propalpha -textureshadows -noskyboxrecurse
```
| -lightmapformat | Description |
|---|---|
| rgbea | plus alpha (bug: vrad++ broke  with `-lightmapformat rgbea` the dynamic models lighting both on stock Gmod dx9 and dx12) |
| rgbea3 | plus alpha per bump |
| rgbeastyle3 | plus alpha per bump per style |

[CompilePal](https://github.com/ruarai/CompilePal/releases) or [CompilePal++](https://github.com/riggs9162/CompilePal) might come in handy for convenience.

**Do not give the name for `light_enviroment`. The CSM will stop working.**

### List of the games with Alpha lightmap support
You can mount this games:
- [Counter-Strike:Global Offensive](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive)
- [Insurgency](https://developer.valvesoftware.com/wiki/Insurgency)
- [Day of Infamy](https://developer.valvesoftware.com/wiki/Day_of_Infamy)
- [Black Mesa](https://developer.valvesoftware.com/wiki/Black_Mesa_(Source))
- [Military Conflict: Vietnam](https://developer.valvesoftware.com/wiki/Military_Conflict:_Vietnam)
- [Blade Symphony](https://store.steampowered.com/app/225600/Blade_Symphony/)
- [Tactical Intervention](https://developer.valvesoftware.com/wiki/Tactical_Intervention) (Download [Tactical Intervention Revived](https://github.com/vingard/Tactical-Intervention-Revived?tab=readme-ov-file#how-to-install)) **require 22th hex patch**.
- ~~[Counter-Strike Online 2](https://developer.valvesoftware.com/wiki/Counter-Strike_Online_2)~~ ([Unofficial CSO2](https://github.com/lateleite/cso2-launcher)) - 100 [bsp format](https://developer.valvesoftware.com/wiki/BSP_(Source)) is not supported by Gmod.
## [Parallax Corrected Cubemaps](https://developer.valvesoftware.com/wiki/Parallax_Corrected_Cubemaps)
[VBSP++ by ficool2](https://ficool2.github.io/HammerPlusPlus-Website/tools.html) allow to save as automatic the data of parallax cubemap to `.vtf` of cubemap and to `.vmt` of the brushes. Use the [parallax_obb](https://developer.valvesoftware.com/wiki/Parallax_obb) entity from [shaderapidx12.fgd](https://github.com/Akabenko/shaderapidx12-gmod/blob/main/bin/win64/shaderapidx12.fgd#L44) to add PCC to the map. See the Valve Wiki page for the guide of [Parallax Corrected Cubemaps Creation](https://developer.valvesoftware.com/wiki/Parallax_Corrected_Cubemaps/Creation). PCC supported both by Brushes and Models. Also see [Guide of PCC usage from Strata Wiki](https://wiki.stratasource.org/graphics/general/parallax_corrected_cubemaps).
## Command line options
|Command|Description|
|-----|-----|
|`-shaderapi`|Allow to load graphical Api.|
|`-no_texture_stream` |Disable texture streaming.|
|`-rubikon`|Allow to use Rubikon physic from TF2. (U can get dll from TF2 bin win64.) Rubikon can cause the freezes on usage.|
## LUA
- [render.GetDXLevel](https://wiki.facepunch.com/gmod/render.GetDXLevel) allow to get actual DirectX level of the client. shaderapidx12 output level `120`.
### Example of DirectX level check on CLIENT
```lua
local dxlevel = render.GetDXLevel()
local dx12 = dxlevel >= 120 and dxlevel <= 122
local my_screenspace_mat = dx12 and Material("pp/ssao_dx12") or Material("pp/ssao_dx9")
```
- [render.SetRenderTargetEx](https://wiki.facepunch.com/gmod/render.SetRenderTargetEx) supports `rtIndex` in range from `0` to `3`.
- [render.GetFullScreenDepthTexture](https://wiki.facepunch.com/gmod/render.GetFullScreenDepthTexture) returns the actual `_rt_FullFrameDepth`. Alias to `_rt_PowerOfTwo` was removed.
## G-Buffer
| Name | Format | Description | MSAA support |
|:---|:---:|:---|:---:|
| [_rt_FullFrameFB](https://wiki.facepunch.com/gmod/render.GetScreenEffectTexture) | IMAGE_FORMAT_RGBA8888 | Default Gmod Frame Buffer with unused alpha 192 depth. | no |
| _rt_Normals | IMAGE_FORMAT_RG88 `mat_gbuffer 1`<br>IMAGE_FORMAT_RGBA8888 `mat_gbuffer 2` | Store encoded WorldNormals as .xy using [Octahedron normal vector encoding](https://knarkowicz.wordpress.com/2014/04/16/octahedron-normal-vector-encoding/) and Encoded Velocity as .zw. Velocity used for Per Object + Camera Motion Blur | yes |
| [_rt_FullFrameDepth](https://wiki.facepunch.com/gmod/render.GetFullScreenDepthTexture) | IMAGE_FORMAT_D32FS8X24 | Hardware Depth with Reversed-Z of the main scene. With 3D-sky and viewmodel. | no |

## Image formats
Image formats based on [default formats of Source SDK 2013](https://github.com/ValveSoftware/source-sdk-2013/blob/80092f45d567dd680e798f1f9245e719f5fe2155/src/public/bitmap/imageformat.h#L33) with enums from [Strata Source](https://wiki.stratasource.org/modding/formats/vtf-v76), [ficool2's formats](https://github.com/ficool2/VTFLib/blob/eaa9d297a1eaf40d9f96ab59b4f92d42281c1bfc/VTFLib/VTFFormat.h#L123) and [Titanfall formats from MareTF](https://github.com/craftablescience/MareTF/blob/3b12a463137a6d36e76e2132fdbfc60885c9601f/src/common/EnumMappings.cpp#L78). In the middle added formats from CS:GO era & DXGI formats, but this enums was shifted.
| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_UNKNOWN | -1 | |
| IMAGE_FORMAT_RGBA8888 | 0 | |
| IMAGE_FORMAT_ABGR8888 | 1 | |
| IMAGE_FORMAT_RGB888 | 2 | |
| IMAGE_FORMAT_BGR888 | 3 | |
| IMAGE_FORMAT_RGB565 | 4 | |
| IMAGE_FORMAT_I8 | 5 | Used as `IMAGE_FORMAT_R8`. |
| IMAGE_FORMAT_IA88 | 6 | Fallback to `IMAGE_FORMAT_RGBA8888`. |
| IMAGE_FORMAT_P8 | 7 | Invalid. |
| IMAGE_FORMAT_A8 | 8 | `DXGI_FORMAT_A8_UNORM`. |
| IMAGE_FORMAT_RGB888_BLUESCREEN | 9 | |
| IMAGE_FORMAT_BGR888_BLUESCREEN | 10 | |
| IMAGE_FORMAT_ARGB8888 | 11 | |
| IMAGE_FORMAT_BGRA8888 | 12 | |
| IMAGE_FORMAT_BC1 | 13 | Same as `IMAGE_FORMAT_DXT1` on D3D9. |
| IMAGE_FORMAT_BC2 | 14 | Same as `IMAGE_FORMAT_DXT3` on D3D9. |
| IMAGE_FORMAT_BC3 | 15 | Same as `IMAGE_FORMAT_DXT5` on D3D9. |
| IMAGE_FORMAT_BGRX8888 | 16 | |
| IMAGE_FORMAT_BGR565 | 17 | |
| IMAGE_FORMAT_BGRX5551 | 18 | |
| IMAGE_FORMAT_BGRA4444 | 19 | |
| IMAGE_FORMAT_DXT1_ONEBITALPHA | 20 | |
| IMAGE_FORMAT_BGRA5551 | 21 | |
| IMAGE_FORMAT_UV88 | 22 | |
| IMAGE_FORMAT_UVWQ8888 | 23 | |
| IMAGE_FORMAT_RGBA16161616F | 24 | |
| IMAGE_FORMAT_RGBA16161616 | 25 | |
| IMAGE_FORMAT_UVLX8888 | 26 | |
| IMAGE_FORMAT_R32F | 27 | |
| IMAGE_FORMAT_RGB323232F | 28 | `DXGI_FORMAT_R32G32B32_FLOAT` |
| IMAGE_FORMAT_RGBA32323232F | 29 | |
| IMAGE_FORMAT_NV_DST16 | 30 | |
| IMAGE_FORMAT_NV_DST24 | 31 | |
| IMAGE_FORMAT_NV_INTZ | 32 | |
| IMAGE_FORMAT_NV_RAWZ | 33 | |
| IMAGE_FORMAT_ATI_DST16 | 34 | |
| IMAGE_FORMAT_ATI_DST24 | 35 | |
| IMAGE_FORMAT_NV_NULL | 36 | Used as `IMAGE_FORMAT_R1`. |
| IMAGE_FORMAT_ATI2N | 37 | BC5. One-surface ATI2N / DXN format. **.vtf** texture format for bump texture. Third layer should be calculated from `.xy`, but `.z` layer is always white. So you can use it in custom shaders and calculate `.z` manual, using `HLSL`. This format used 3Dc block-based compression technique: [ATI Radeon X800 3Dc™ White Paper](https://web.archive.org/web/20051030091037/http://www.ati.com/products/radeonx800/3DcWhitePaper.pdf). |
| IMAGE_FORMAT_ATI1N | 38 | BC4. Two-surface ATI1N **.vtf** format. |
| IMAGE_FORMAT_DXT1_RUNTIME | 39 | Invalid. |
| IMAGE_FORMAT_DXT5_RUNTIME | 40 | |
| IMAGE_FORMAT_D32F | 41 |  |
| IMAGE_FORMAT_D24S8 | 42 | Default format for Hardware depth. |
| IMAGE_FORMAT_R24G8 | 43 |  |
| IMAGE_FORMAT_D24X8 | 44 | |
| IMAGE_FORMAT_D32FS8X24 | 45 |  |
| IMAGE_FORMAT_RG1616F | 46 | Useful for vertex textures. Used for Velocity buffer. `IMAGE_FORMAT_RG1616F` and `IMAGE_FORMAT_RG3232F` would be a great format for Variance Shadow Maps (VSM shadow filtering), as well as for Dual paraboloid point lights. Not avable for `POSIX`. <br>VSM layers:<br>`.R` - Depth<br>`.G` - Depth^2 |
| IMAGE_FORMAT_RG3232F | 47 | |
| IMAGE_FORMAT_R16F | 48 | |
| IMAGE_FORMAT_RGB111110F | 49 | HDR 32 bit format. |
| IMAGE_FORMAT_R1 | 50 | With fallback to `IMAGE_FORMAT_R8`. |
| IMAGE_FORMAT_RG88 | 51 |  |
| IMAGE_FORMAT_R9G9B9E5_SHAREDEXP | 52 |  |
| IMAGE_FORMAT_R16 | 53 |  |
| IMAGE_FORMAT_R32 | 54 | Used for compute shader tonemapping from Titanfall. |
| IMAGE_FORMAT_RGBA1010102 | 55 | 10 bit-per component render targets. |
| IMAGE_FORMAT_BGRA1010102 | 56 | |
| IMAGE_FORMAT_RGBX8888 | 57 | |
| IMAGE_FORMAT_RG1616 | 58 | |
| IMAGE_FORMAT_RG3232_UINT | 59 | |
| IMAGE_FORMAT_RGBA32323232_UINT | 60 | |
| IMAGE_FORMAT_UNUSED0 | 61 | |
| IMAGE_FORMAT_UNUSED1 | 62 | |
| IMAGE_FORMAT_UNUSED2 | 63 | |
| IMAGE_FORMAT_UNUSED3 | 64 | |
| IMAGE_FORMAT_UNUSED4 | 65 | |
| IMAGE_FORMAT_TITANFALL_BC6H | 66 | 7.5 vtf Titanfall DX11 format. Use [MareTF](https://github.com/craftablescience/MareTF). |
| IMAGE_FORMAT_TITANFALL_BC7 | 67 | 7.5 vtf Titanfall DX11 format. |
| IMAGE_FORMAT_INTZ | 68 | Legacy format from D3D9. Non functional on D3D11. |
| IMAGE_FORMAT_R8 | 69 | 7.6 vtf Strata Source DX11 format. Use [vtfedit++](https://github.com/ficool2/VTFLib/releases). |
| IMAGE_FORMAT_BC7 | 70 | 7.6 vtf Strata Source DX11 format. |
| IMAGE_FORMAT_BC6H | 71 | 7.6 vtf Strata Source DX11 format. |
| IMAGE_FORMAT_BC6H_UNSIGNED | 72 | 7.6 vtfedit++ ficool2 format. |
| IMAGE_FORMAT_BC5 | 73 | 7.6 vtfedit++ ficool2 format. Same as ATI1N. |
| IMAGE_FORMAT_BC4 | 74 | 7.6 vtfedit++ ficool2 format. Same as ATI2N. |


