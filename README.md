# TactileAtlas Spatial Touch Navigator

## TactileAtlas

A spatial touch navigator that converts a visual map into large zones, labels, keyboard focus, and optional vibration cues for low-vision exploration.

```mermaid
flowchart LR
T[Touch or keyboard input] --> F[Visible and haptic feedback] --> S[State update] --> R[Recovery or next action]
```

## Run

Open `index.html` in a modern browser. No server, account, API, or build process is required.

## Quality decisions

- Large touch targets and visible focus states.
- Keyboard-accessible interaction.
- Live status announcements.
- Reduced-motion or quiet-mode support where relevant.
- No decorative dependency that blocks the task.

The project is a design prototype, not a clinical accessibility certification. Validate with representative users and assistive technologies.

## License

MIT
