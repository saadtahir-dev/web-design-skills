# Rive

From `rive-interactive` (freshtechbro/claudedesignskills). State-machine vector runtime with inputs and ViewModels. Prefer Rive over Lottie when the asset needs interactive states, not only timeline playback.

Runtime is framework-agnostic; React examples below use the React package. **[added]** Package name drift: sources use `rive-react`; current official packages are often `@rive-app/react-canvas` / `@rive-app/canvas`. Verify against [rive.app/docs](https://rive.app/docs) before install; APIs below match the source skill's `rive-react` shape.

## Concepts

- **States / transitions** in the editor
- **Inputs:** boolean (`value`), number (`value`), trigger (`fire()`)
- **ViewModels:** string / number / color / enum / trigger bindings from app → artboard
- **Events:** animation → app (`EventType.RiveEvent`)

## React basics

```bash
npm install @rive-app/react-canvas
```

```jsx
import { useRive, useStateMachineInput } from '@rive-app/react-canvas';

function InteractiveButton() {
  const { rive, RiveComponent } = useRive({
    src: 'button.riv',
    stateMachines: 'Button State Machine',
    autoplay: true,
  });
  const hover = useStateMachineInput(rive, 'Button State Machine', 'isHovered', false);
  const click = useStateMachineInput(rive, 'Button State Machine', 'isClicked', false);

  return (
    <div
      onMouseEnter={() => { if (hover) hover.value = true; }}
      onMouseLeave={() => { if (hover) hover.value = false; }}
      onClick={() => click?.fire()}
    >
      <RiveComponent style={{ width: 200, height: 100 }} />
    </div>
  );
}
```

## ViewModels

Set `autoBind: false` for manual binding. Hooks: `useViewModel`, `useViewModelInstance`, `useViewModelInstanceString` / `Number` / `Color` / `Enum` / `Trigger`. Colors are hex **numbers**. Clean event listeners on unmount (`rive.off`).

## Preload / perf

`useRiveFile({ src })` → pass `riveFile`. `useOffscreenRenderer`. Keep artboards lean; minimize bones; pause offscreen. Wire scroll triggers via GSAP ScrollTrigger (`web-motion-scroll`), not window scroll listeners.

## Reduced motion

If `prefers-reduced-motion: reduce`, skip autoplay decorative state machines; show a static artboard frame or a reduced state.

## Pitfalls

- Input / state machine names must match the editor exactly; null-check before use.
- Events need `automaticallyHandleEvents: true` (or manual equivalent).
- Do not fight Motion/GSAP on the same canvas properties; animate the wrapper only.
