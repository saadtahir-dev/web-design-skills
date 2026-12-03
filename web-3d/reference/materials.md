# Three.js materials

From `threejs-webgl` `references/materials_guide.md`.

## Picker

```
Need lighting?
├─ NO → MeshBasicMaterial
└─ YES → Need PBR?
    ├─ NO → Specular highlights?
    │   ├─ YES → MeshPhongMaterial (legacy)
    │   └─ NO → MeshLambertMaterial (mobile-friendly)
    └─ YES → Advanced (clearcoat / transmission)?
        ├─ YES → MeshPhysicalMaterial
        └─ NO → MeshStandardMaterial (default modern)
```

| Material | Lighting | Cost | Use |
|---|---|---|---|
| MeshBasicMaterial | No | Lowest | UI, unlit, debug |
| MeshLambertMaterial | Diffuse | Low | Mobile matte |
| MeshPhongMaterial | Specular | Med | Legacy shininess |
| MeshStandardMaterial | PBR | Med | Most production meshes |
| MeshPhysicalMaterial | PBR+ | Higher | Glass, clearcoat, car paint |
| MeshToonMaterial | Toon | Low | Stylized |
| ShaderMaterial | Custom | Varies | Full control |

## MeshStandardMaterial (default)

```js
new THREE.MeshStandardMaterial({
  color: 0xffffff,
  roughness: 0.5, // 0 mirror … 1 matte
  metalness: 0.0, // 0 dielectric … 1 metal
  map, normalMap, roughnessMap, metalnessMap, aoMap, emissiveMap,
  envMap, envMapIntensity: 1,
});
```

Roughness guide: 0 chrome; ~0.2 wet/varnish; ~0.5 plastic; ~0.8 concrete; 1 chalk.

## MeshPhysicalMaterial extras

`clearcoat`, `clearcoatRoughness`, `transmission`, `thickness`, `ior`, `sheen` for glass/coat/fabric. Costly; mobile should often fall back to Standard.

## Shared props

`transparent`, `opacity`, `side` (`FrontSide` / `DoubleSide`), `depthWrite`, `wireframe`, `flatShading`. Dispose materials when done. Share one material across meshes when looks match.
