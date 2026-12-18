<div align="center">

<h1>harukas</h1>

<b>graphics · webgpu · procedural 3d · shaders</b>

</div>

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,ts,js,python,c,cpp,react,vue,nodejs&perline=9" alt="languages" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=threejs,blender,unity,p5js,html,css,vite,tailwind,astro&perline=9" alt="graphics and frontend" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=docker,git,github,linux,vscode,vim,figma&perline=7" alt="tooling" />
</p>

<p align="center">
  <a href="https://ghfind.com/u/abenoharukas"><img src="https://ghfind.com/api/badge/abenoharukas?lang=zh" alt="ghfind: Lv.77 炼虚 · 77/100"></a>
</p>

<p align="center">
  <a href="https://ghfind.com/u/abenoharukas"><img src="https://ghfind.com/api/card/mini/abenoharukas?variant=bars&lang=zh" alt="ghfind 六维评分：Lv.77 炼虚，前 11%，第 3,441 / 31,354" width="440"></a>
</p>

---

<h2 align="center">street-nsgo</h2>

<p align="center">
  <b>A pure-Go native 3D Japanese townscape &amp; skyscraper client driving WebGPU / WGSL directly — zero cgo, 60 fps.</b><br/>
  <a href="https://github.com/abenoharukas/street-nsgo"><b>github.com/abenoharukas/street-nsgo</b></a> &nbsp;·&nbsp; WebGPU browser edition: <a href="https://blenderworks.lumixraku.org"><b>blenderworks.lumixraku.org</b></a>
</p>

[![street-nsgo — rainy night Shotengai with wet-asphalt SSR and 80s Cel-Anime shading](./assets/street-nsgo-rain.png)](https://github.com/abenoharukas/street-nsgo)

| 4-Track Elevated Viaduct &amp; Podium (`80s Cel-Anime`) | Hilltop Suzuran Arch Panorama (`Physical PBR`) |
| :---: | :---: |
| [![Railway Viaduct Cel](./assets/street-nsgo-railway.png)](https://github.com/abenoharukas/street-nsgo) | [![Hilltop Dusk PBR](./assets/street-nsgo-dusk-pbr.png)](https://github.com/abenoharukas/street-nsgo) |

<p align="center"><sub>Go (zero cgo) · NSGo / NSGo Game · WebGPU / WGSL · Blender Python · Three.js TSL &nbsp;|&nbsp; <a href="https://github.com/abenoharukas/street-nsgo">native source</a> · <a href="https://github.com/abenoharukas/street-web">web source</a></sub></p>

**Go on the client, straight to WebGPU.** Windowing, native HUD controls, `EXT_meshopt_compression` + `KHR_mesh_quantization` glTF decoding, spatial culling, lighting systems, and custom WGSL passes all run in pure Go without `cgo`.

**Dual real-time pipelines: Physical PBR &amp; 80s Cel-Anime.** Switch live between Cook-Torrance PBR (hemisphere IBL, CSM shadows, SSAO, ACES Filmic, HDR bloom) and an 80s Gouache + Cel-Anime pipeline (triplanar brushwork, 3-band cel shading, `1/z` ink outlines, Rostrum-stand film halation, and rainy wet-asphalt SSR).

**16 km frustum at 60 fps.** Multi-tier `StaticMegaBatch` chunking across a 24 km terrain collapses untextured materials into single draw calls, paired with `0.00 ms` cached software Hi-Z occlusion, single-quad Ray-Box 3D window interior parallax, and a `600×288×600` (1 m) 3D voxel grid occluding 1,024 active point lights plus 64-circuit / `64×128` per-room tower lighting.

**Engine-level Reversed-Z, zero Z-fighting hacks.** Full `0.25 m → 16,000 m` `Depth32Float` Reversed-Z projection and automatic coplanar conflict resolution (`ResolveStaticCoplanarConflicts`) upstreamed into the engine eliminate road-marking and facade flicker without per-asset patches.
