# Three.js (WebGL / WebGPU)

From `threejs-webgl` (freshtechbro). Code-first 3D. **No R3F** in this skill.

## Minimal scene

```js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x333333);

const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 2, 5);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 2)); // [merged]
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.shadowMap.enabled = true;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.AmbientLight(0xffffff, 0.5));
const key = new THREE.DirectionalLight(0xffffff, 1);
key.position.set(5, 10, 7.5);
key.castShadow = true;
scene.add(key);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

const clock = new THREE.Clock();
function animate() {
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
}
animate();

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
```

WebGPU: `import * as THREE from 'three/webgpu'` + `WebGPURenderer` + `setAnimationLoop`.

## Building blocks

- **Geometry + Material → Mesh.** Reuse geometries/materials; `InstancedMesh` for many identical objects.
- **Lights:** Ambient + Directional (three-point) as base; Point/Spot/Hemisphere as needed. Limit realtime lights.
- **Textures:** `TextureLoader`; set `colorSpace = SRGBColorSpace` on color maps; power-of-two sizes; mipmaps.
- **glTF:** `GLTFLoader` + `DRACOLoader`. Traverse to enable shadows; `AnimationMixer` + `clock.getDelta()`.
- **Shadows:** enable on renderer, light, and meshes; tighten shadow camera frustum; smaller maps on mobile.
- **Raycasting:** NDC from pointer → `intersectObjects`.
- **Groups / names:** organize; `getObjectByName`.
- **Postprocessing:** `EffectComposer` sparingly; lower res on mobile.
- **Shaders:** `ShaderMaterial` when materials do not cover the look.
- **GSAP:** tween `camera.position` / `mesh.rotation` with cleanup; one owner for those props.

## Interaction with UI motion

Animate DOM wrappers with Motion/CSS; do not mix Motion and Three writing the same transform without a clear bridge (motion values → `useFrame` was an R3F pattern; here update mesh in the rAF loop from a single source).

## Dispose

```js
scene.traverse((obj) => {
  if (obj.geometry) obj.geometry.dispose();
  if (obj.material) {
    const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
    mats.forEach((m) => m.dispose());
  }
});
renderer.dispose();
```

## Pitfalls

- Creating geometry inside the animation loop.
- Forgetting resize → aspect / projection update.
- Z-fighting: tighten near/far; `polygonOffset`.
- Color space mismatches (washed or too dark textures).
- Full `devicePixelRatio` on 3x displays.
- No reduced-motion path (auto OrbitControls damping forever).
