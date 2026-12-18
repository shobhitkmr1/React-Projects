# System Design & Architecture — React Projects

This document details the repository architecture, dependency-isolation model, CI/CD verification pipeline, and the target system design for projects housed in **React-Projects**.

---

## 1. Multi-Project Repository Design

### Isolation Strategy
Rather than coupling multiple experimental or portfolio React apps to a single root bundler configuration, `React-Projects` follows an **isolated per-project directory model**:

- Each project lives in its own top-level category directory (for example, `E-Signature/signature/`) with an independent `package.json` and `package-lock.json`.
- **Benefits**:
  - Zero cross-project dependency conflicts (one app can run CRA 5 / React 18 while newer projects adopt Vite / React 19).
  - Independent CI build & test jobs scoped by `working-directory`.
  - Clean cloning and extraction if a sub-project is later promoted to its own repository.
- **Trade-off**:
  - Shared UI primitives or utilities are not shared across apps without introducing a workspace manager (such as npm workspaces or Turborepo) at the root.

---

## 2. Current Project Topology (`E-Signature/signature`)

`E-Signature/signature` is currently at its **Create React App (`v0.1.0`) baseline** (`react: 18.2.0`, `react-scripts: 5.0.1`).

### Runtime & Build Pipeline

```mermaid
flowchart LR
    HTML["public/index.html (#root)"] --> Entry["src/index.js"]
    Entry --> App["src/App.js (Root Component)"]
    Entry --> Vitals["src/reportWebVitals.js (web-vitals)"]
    App --> Styles["src/App.css & src/logo.svg"]
    Tests["src/App.test.js + src/setupTests.js"] --> Jest["Jest + React Testing Library"]
    Webpack["react-scripts (Webpack 5 + Babel)"] --> Bundle["build/static/ (JS + CSS chunks)"]
```

### Existing Modules

| File | Responsibility |
| --- | --- |
| `public/index.html` | HTML5 document shell providing `#root`, PWA manifest link, and `%PUBLIC_URL%` asset resolution |
| `src/index.js` | Mounts `<App />` inside `<React.StrictMode>` via `ReactDOM.createRoot` and invokes `reportWebVitals()` |
| `src/App.js` | Root React component currently rendering the starter screen |
| `src/reportWebVitals.js` | Lazy-loads `web-vitals` (`getCLS`, `getFID`, `getFCP`, `getLCP`, `getTTFB`) when passed a callback |
| `src/setupTests.js` | Registers `@testing-library/jest-dom` custom DOM assertions |
| `src/App.test.js` | Smoke test verifying `<App />` renders without throwing |

---

## 3. Target System Design: E-Signature Studio (Blueprint)

When `E-Signature/signature` is built out beyond its starter template, the following client-side architecture satisfies responsive drawing, undo/redo history, and privacy-first export without requiring a backend server.

### Target Component & Data Flow

```mermaid
flowchart TB
    subgraph UI["Presentation Layer"]
        Toolbar["Toolbar (Pen Width, Color, Mode, Clear, Undo/Redo, Export)"]
        Canvas["SignatureCanvas (HTML5 Canvas + Pointer Events)"]
        TypeMode["TypedSignature (Font Preview -> Canvas Rasterizer)"]
    end

    subgraph State["Client State & History"]
        Store["useSignatureStore (React State / Reducer)"]
        History["Command Stack (strokes[], redoStack[])"]
    end

    subgraph Export["Client-Side Export Pipeline"]
        Trim["Bounding-Box Alpha Trimmer"]
        PngExp["PNG Exporter (canvas.toBlob)"]
        SvgExp["SVG Path Serializer (<path d=...>)"]
    end

    Toolbar --> Store
    Canvas -->|"pointerdown / pointermove / pointerup"| Store
    TypeMode --> Store
    Store <--> History
    Store --> Canvas
    Store --> Trim
    Trim --> PngExp
    Trim --> SvgExp
```

### Target Interaction Sequence (Stroke & Export)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Canvas as SignatureCanvas
    participant Store as Signature Reducer
    participant History as Undo/Redo Stack
    participant Exporter as PNG/SVG Exporter

    User->>Canvas: Pointer down + drag + up
    Canvas->>Store: COMMIT_STROKE(points[], color, width)
    Store->>History: Push stroke, clear redoStack
    Store-->>Canvas: Re-render via requestAnimationFrame

    User->>Canvas: Click Undo
    Canvas->>Store: UNDO()
    Store->>History: Pop stroke -> push to redoStack
    Store-->>Canvas: Redraw remaining strokes

    User->>Exporter: Click Export PNG / SVG
    Exporter->>Exporter: Compute ink bounding box & serialize locally
    Exporter-->>User: Trigger browser Blob download (zero network upload)
```

### Key Architectural Decisions (Target Design)
1. **Pointer Events over Mouse/Touch Split**: Using unified `PointerEvent` handlers (`onPointerDown`, `onPointerMove`, `onPointerUp`) with `setPointerCapture` supports mouse, touch, and stylus pressure uniformly.
2. **Vector Stroke Storage**: Storing strokes as arrays of `{ x, y, pressure }` points rather than raw canvas bitmaps keeps undo/redo memory `O(strokes)` instead of `O(width * height * historyDepth)`, supports high-DPI (`devicePixelRatio`) resizing cleanly, and enables lossless SVG path export.
3. **Zero-Server Privacy Boundary**: All signature rendering and PNG/SVG serialization run exclusively in browser memory; no biometric/signature image leaves the user's device.

---

## 4. CI/CD & Quality Gates

Every push or pull request to `main` executes `.github/workflows/ci.yml`:

```mermaid
flowchart LR
    Trigger["Push / PR to main"] --> Checkout["actions/checkout@v4"]
    Checkout --> Matrix["Node.js Matrix (20, 22)"]
    Matrix --> Install["npm ci (E-Signature/signature)"]
    Install --> Test["CI=true npm test (Jest + RTL)"]
    Test --> Build["npm run build (Production Bundle)"]
```

### Quality Requirements for New Projects
Any new React project added to `React-Projects` must:
1. Live in its own dedicated directory with a clean `package.json`, lockfile, and project `README.md`.
2. Exclude `node_modules/`, `build/`, and `.env*` files via `.gitignore`.
3. Pass automated tests (`npm test`) and an error-free production build (`npm run build`).
4. Be registered in the root `README.md` Project Index and `.github/workflows/ci.yml`.
