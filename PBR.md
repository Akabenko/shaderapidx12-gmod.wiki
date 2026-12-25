Used [PBR_(Strata_shader)](https://developer.valvesoftware.com/wiki/PBR_(Strata_shader)) as a modified version of [Thexa4's PBR shader](https://developer.valvesoftware.com/wiki/Adding_PBR_to_your_mod) from [Alien Swarm: Reactive Drop](https://developer.valvesoftware.com/wiki/Alien_Swarm:_Reactive_Drop), [Commit link](https://github.com/ReactiveDrop/reactivedrop_public_src/commit/6fded2eb012b5f832e8cb5226c2e781d387cec08).

## Supported Parameters

### Basics

| Parameter | Type | Description |
|---|---|---|
| [`$basetexture`](https://developer.valvesoftware.com/wiki/$basetexture) | texture | Base texture with lighting built in. |
| [`$basetexture2`](https://developer.valvesoftware.com/wiki/$basetexture2) | texture | Blended texture for use with displacements |

### Appearance

| Parameter | Type | Description |
|---|---|---|
| [`$basetexturetransform`](https://developer.valvesoftware.com/wiki/$basetexturetransform) | matrix | Transforms the texture before use in the material. This does not affect [lightmaps](https://developer.valvesoftware.com/wiki/Lightmap) on the surface. |
| [`$color`](https://developer.valvesoftware.com/wiki/$color) | RGB matrix | Adjusts the color of the texture |
| [`$color2`](https://developer.valvesoftware.com/wiki/$color2) | RGB matrix | Ditto |
| [`$frame`](https://developer.valvesoftware.com/wiki/$frame) | int | Sets which frame to use if $basetexture is animated |
| [`$frame2`](https://developer.valvesoftware.com/wiki/$frame2) | int | Sets which frame to use if $basetexture2 is animated |
| [`$srgbtint`](https://developer.valvesoftware.com/wiki/$srgbtint) | RGB matrix | Tint value to be applied when running on new-style srgb parts |

### Flashlight

| Parameter | Type | Description |
|---|---|---|
| [`$flashlighttexture`](https://developer.valvesoftware.com/wiki/$flashlighttexture) | texture | Flashlight spotlight shape texture (default is effects/flashlight001) |
| [`$flashlighttextureframe`](https://developer.valvesoftware.com/wiki/$flashlighttextureframe) | int | Animation frame to use if $flashlighttexture is animated |

### PBR

| Parameter | Type | Description |
|---|---|---|
| [`$mraotexture`](https://developer.valvesoftware.com/wiki/$mraotexture) | texture | Defines an MRAO map to use. Needed for the texture to actually use PBR features. Metalness is on the red channel, roughness is on the green, and ambient occlusion is on the blue channel. |
| [`$mraoframe`](https://developer.valvesoftware.com/wiki/$mraoframe) | int | Frame to use if $mraotexture is animated |
| [`$mraotexture2`](https://developer.valvesoftware.com/wiki/$mraotexture2) | texture | Defines an MRAO map to use for the blended texture. Needed for the texture to actually use PBR features. Metalness is on the red channel, roughness is on the green, and ambient occlusion is on the blue channel. |
| [`$mraoframe2`](https://developer.valvesoftware.com/wiki/$mraoframe2) | int | Frame to use if $mraotexture2 is animated |
| [`$parallax`](https://developer.valvesoftware.com/wiki/$parallax) | boolean | Enables parallax mapping on the material. Needs a heightmap embedded into the alpha channel of the Bumpmap to work |
| [`$mraoscale`](https://developer.valvesoftware.com/wiki/$mraoscale) | RGB matrix | Specifies the strength of Metalness(R), Roughness(G), and Ambient Occlusion(B) for $mraotexture |
| [`$mraoscale2`](https://developer.valvesoftware.com/wiki/$mraoscale2) | RGB matrix | Specifies the strength of Metalness(R), Roughness(G), and Ambient Occlusion(B) for $mraotexture2 |
| [`$parallaxdepth`](https://developer.valvesoftware.com/wiki/$parallaxdepth) | float | Defines the depth of the parallax map. Essentially the intensity of the heightmap. 0.10 is a good start. |
| [`$parallaxcenter`](https://developer.valvesoftware.com/wiki/$parallaxcenter) | float | Defines the center of the parallax map. Essentially how deep the highest point is. This is often used to make the parallax mapping flush with a wall or floor, as if it is not flush it can visually extend past the floor, which can be very distracting. 0.5 is a good starting point. |
| [`$blendtintbymraoalpha`](https://developer.valvesoftware.com/wiki/$blendtintbymraoalpha) | bool | Blend tint by the alpha channel in MRAO texture. Similar to $blendtintbybasealpha for [VLG](https://developer.valvesoftware.com/wiki/VertexLitGeneric) |
| [`$model`](https://developer.valvesoftware.com/wiki/$model) | bool | Enables its use on models. *Must* be set to work on models. |

### Lighting

| Parameter | Type | Description |
|---|---|---|
| [`$bumpmap`](https://developer.valvesoftware.com/wiki/$bumpmap) | texture | Sets the normal map (new way of setting normalmap) |
| [`$bumpframe`](https://developer.valvesoftware.com/wiki/$bumpframe) | int | Frame to use if $bumpmap is animated. |
| [`$bumpmap2`](https://developer.valvesoftware.com/wiki/$bumpmap2) | texture | Sets the normal map to blend to (new way of setting normalmap) |
| [`$bumpframe2`](https://developer.valvesoftware.com/wiki/$bumpframe2) | int | Frame to use if $bumpmap2 is animated. |
| [`$normaltexture`](https://developer.valvesoftware.com/wiki/$normaltexture) | texture | Normal map texture (deprecated, use $bumpmap) |
| [`$emissiontexture`](https://developer.valvesoftware.com/wiki/$emissiontexture) | texture | Allows setting an emission texture. Enabled self illumination. |
| [`$emissionframe`](https://developer.valvesoftware.com/wiki/$emissionframe) | int | Frame to use if $emissiontexture is animated. |
| [`$emissiontexture2`](https://developer.valvesoftware.com/wiki/$emissiontexture2) | texture | Allows setting an emission texture to blend to. Enabled self illumination. |
| [`$emissionframe2`](https://developer.valvesoftware.com/wiki/$emissionframe2) | int | Frame to use if $emissiontexture2 is animated. |
| [`$emissionscale`](https://developer.valvesoftware.com/wiki/$emissionscale) | RGB matrix | Color to multiply $emissiontexture with |
| [`$emissionscale2`](https://developer.valvesoftware.com/wiki/$emissionscale2) | RGB matrix | Color to multiply $emissiontexture2 with |
| [`$hsv`](https://developer.valvesoftware.com/wiki/$hsv) | RGB matrix | HSV color to transform $basetexture texture with |
| [`$hsv_blend`](https://developer.valvesoftware.com/wiki/$hsv_blend) | bool | Blend untransformed color and HSV transformed color |

### Reflection

| Parameter | Type | Description |
|---|---|---|
| [`$envmap`](https://developer.valvesoftware.com/wiki/$envmap) | cubemap | Specular reflections |
| [`$envmapframe`](https://developer.valvesoftware.com/wiki/$envmapframe) | int | Frame to use if material specified in $envmap is animated |

### Transparency

| Parameter | Type | Description |
|---|---|---|
| [`$alpha`](https://developer.valvesoftware.com/wiki/$alpha) | float | Scales the opacity of an entire material. |
| [`$alphatestreference`](https://developer.valvesoftware.com/wiki/$alphatestreference) | float | Specifies the minimum color value of the alpha channel in which the effect is rounded to 255. A value of ".3" will create a thicker shape while a value of ".7" will create a thinner shape. |

---

## New parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$speculartexture` | texture | | Specular F0 RGB map. |
| `$emissionfresnel` | vec4 | off | Fresnel ranges and exponent for emissive texture blending, e.g. `[1 1 1 2]`. |
| `$blendtintbybasealpha` | bool | 0 | Use the base alpha to blend in the `$color` modulation. |
| `$blendtintcoloroverbase` | float | 0 | Blend between tint acting as a multiplication and as a replace. |
| `$brdf_integration` | texture | `dev/brdf_integration` | BRDF integration lookup texture. |

### Parallax quality

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$parallaxdither` | bool | 0 | Apply dithering to parallax to improve quality. |
| `$parallaxscale` | float | 1 | Multiplies the number of parallax samples. **Can be expensive.** |

### ORM textures

ORM is the alternative packing to MRAO. If an ORM texture is set, it replaces the MRAO texture of the same layer.

| Parameter | Type | Description |
|---|---|---|
| `$ormtexture` | texture | Ambient occlusion in R, roughness in G, metalness in B. |
| `$ormtexture2` | texture | ORM texture for layer 2. |

### Cubemap

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$envmaptint` | color | `[1 1 1]` | Tint of the cubemap reflection. |
| `$envmaplightscale` | float | 0 | How much the surface lighting scales the cubemap reflection. |
| `$envmaplightscaleminmax` | vec2 | `[0 1]` | Range for `$envmaplightscale`. |

### Detail

| Parameter | Type | Default | Description |
|---|---|---|---|
| [`$detail`](https://developer.valvesoftware.com/wiki/$detail) | texture | | Detail texture. |
| `$detailframe` | integer | 0 | Frame number for `$detail`. |
| `$detailscale` | float | 4 | UV scale of the detail texture. |
| `$detailtransform` | matrix | identity | UV transform of the detail texture. |
| `$detailmask` | texture | | Mask for the detail texture. |
| `$detailblendmode` | integer | 0 | Detail blend mode, 0 to 11. |
| `$detailblendfactor` | float | 1 | Strength of the detail blend. |
| `$detailtint` | color | `[1 1 1]` | Tint of the detail texture. |

### Decal

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$decaltexture` | texture | | Decal color texture. |
| `$decalmrao` | texture | white | Decal MRAO texture. |
| `$decalbump` | texture | flat | Decal normal texture. |
| `$decaltint` | vec4 | `[1 1 1 1]` | Decal tint. |
| `$decalmraointensity` | vec3 | `[1 1 1]` | Intensity of the decal metalness, roughness and ambient occlusion. |
| `$decalbumpintensity` | float | 1 | Intensity of the decal normal. |

### Subsurface scattering

Models only. Does not work with `$parallax`.

| Parameter | Type | Description |
|---|---|---|
| `$sss_controltexture` | texture | Enables subsurface scattering. R = thickness, G = curvature. |
| `$sss_thicknessflip` | bool | Flips the thickness from `$sss_controltexture`. |
| `$sss_thicknessexponent` | float | Exponent for the thickness. |
| `$sss_curvatureflip` | bool | Flips the curvature from `$sss_controltexture`. |
| `$sss_curvatureexponent` | float | Exponent for the curvature. |
| `$sss_preintegrationlut` | texture | RGB preintegration lookup. X is theta, Y is 1/curvature. |

### Other

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$flashlightnolambert` | bool | 0 | Ignore normals when computing dynamic lighting. |
| `$alphadither` | bool | 0 | Dithered alpha test. |
| `$tessellation` | integer | 0 | Enables tessellation. 0 = off. |
| `$disablecsmlookup` | bool | 0 | Skip the cascaded shadow lookup (faster). Models only. |
| [`$treesway`](https://developer.valvesoftware.com/wiki/$treesway) | integer | 0 | Tree sway mode, 0 to 2. 0 = off. |
