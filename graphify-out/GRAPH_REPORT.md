# Graph Report - .  (2026-05-11)

## Corpus Check
- Corpus is ~23,470 words - fits in a single context window. You may not need a graph.

## Summary
- 52 nodes · 36 edges · 20 communities detected
- Extraction: 50% EXTRACTED · 50% INFERRED · 0% AMBIGUOUS · INFERRED: 18 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Theming and Core Components|Theming and Core Components]]
- [[_COMMUNITY_Branding and Assets|Branding and Assets]]
- [[_COMMUNITY_Expo Ecosystem Documentation|Expo Ecosystem Documentation]]
- [[_COMMUNITY_React Logo Variants|React Logo Variants]]
- [[_COMMUNITY_External Links|External Links]]
- [[_COMMUNITY_Modal Screen|Modal Screen]]
- [[_COMMUNITY_Haptic Feedback|Haptic Feedback]]
- [[_COMMUNITY_Hello Wave Component|Hello Wave Component]]
- [[_COMMUNITY_iOS Icon Symbols|iOS Icon Symbols]]
- [[_COMMUNITY_Universal Icon Symbols|Universal Icon Symbols]]
- [[_COMMUNITY_Project Reset Script|Project Reset Script]]
- [[_COMMUNITY_Detection Script|Detection Script]]
- [[_COMMUNITY_ESLint Configuration|ESLint Configuration]]
- [[_COMMUNITY_Expo Environment Types|Expo Environment Types]]
- [[_COMMUNITY_Explore Tab|Explore Tab]]
- [[_COMMUNITY_Index Tab|Index Tab]]
- [[_COMMUNITY_Tabs Layout|Tabs Layout]]
- [[_COMMUNITY_Collapsible Component|Collapsible Component]]
- [[_COMMUNITY_Theme Constants|Theme Constants]]
- [[_COMMUNITY_Color Scheme Hook|Color Scheme Hook]]

## God Nodes (most connected - your core abstractions)
1. `useThemeColor()` - 5 edges
2. `useColorScheme()` - 4 edges
3. `Expo App` - 4 edges
4. `Android Icon Foreground` - 4 edges
5. `Chevron Logo Design Concept` - 4 edges
6. `ParallaxScrollView()` - 3 edges
7. `App Icon` - 3 edges
8. `React Logo` - 3 edges
9. `RootLayout()` - 2 edges
10. `ThemedText()` - 2 edges

## Surprising Connections (you probably didn't know these)
- `ThemedText()` --calls--> `useThemeColor()`  [INFERRED]
  components\themed-text.tsx → hooks\use-theme-color.ts
- `ThemedView()` --calls--> `useThemeColor()`  [INFERRED]
  components\themed-view.tsx → hooks\use-theme-color.ts
- `RootLayout()` --calls--> `useColorScheme()`  [INFERRED]
  app\_layout.tsx → hooks\use-color-scheme.web.ts
- `ParallaxScrollView()` --calls--> `useThemeColor()`  [INFERRED]
  components\parallax-scroll-view.tsx → hooks\use-theme-color.ts
- `ParallaxScrollView()` --calls--> `useColorScheme()`  [INFERRED]
  components\parallax-scroll-view.tsx → hooks\use-color-scheme.web.ts

## Hyperedges (group relationships)
- **App Icon Composition** — app_icon, android_icon_background, android_icon_foreground [INFERRED 0.90]
- **React Logo Variants** — react_logo, react_logo_2x, react_logo_3x, partial_react_logo [INFERRED 0.95]
- **Chevron Branding Assets** — app_icon, android_icon_foreground, android_icon_monochrome, favicon, chevron_logo_concept [INFERRED 0.90]

## Communities

### Community 0 - "Theming and Core Components"
Cohesion: 0.18
Nodes (6): RootLayout(), ParallaxScrollView(), ThemedText(), ThemedView(), useColorScheme(), useThemeColor()

### Community 1 - "Branding and Assets"
Cohesion: 0.43
Nodes (7): Android Icon Background, Android Icon Foreground, Android Icon Monochrome, App Icon, Chevron Logo Design Concept, Favicon, Splash Icon

### Community 2 - "Expo Ecosystem Documentation"
Cohesion: 0.4
Nodes (5): create-expo-app, Expo, Expo App, Expo Go, File-based Routing

### Community 3 - "React Logo Variants"
Cohesion: 0.5
Nodes (4): Partial React Logo, React Logo, React Logo @2x, React Logo @3x

### Community 4 - "External Links"
Cohesion: 0.67
Nodes (0): 

### Community 5 - "Modal Screen"
Cohesion: 1.0
Nodes (0): 

### Community 6 - "Haptic Feedback"
Cohesion: 1.0
Nodes (0): 

### Community 7 - "Hello Wave Component"
Cohesion: 1.0
Nodes (0): 

### Community 8 - "iOS Icon Symbols"
Cohesion: 1.0
Nodes (0): 

### Community 9 - "Universal Icon Symbols"
Cohesion: 1.0
Nodes (0): 

### Community 10 - "Project Reset Script"
Cohesion: 1.0
Nodes (0): 

### Community 11 - "Detection Script"
Cohesion: 1.0
Nodes (0): 

### Community 12 - "ESLint Configuration"
Cohesion: 1.0
Nodes (0): 

### Community 13 - "Expo Environment Types"
Cohesion: 1.0
Nodes (0): 

### Community 14 - "Explore Tab"
Cohesion: 1.0
Nodes (0): 

### Community 15 - "Index Tab"
Cohesion: 1.0
Nodes (0): 

### Community 16 - "Tabs Layout"
Cohesion: 1.0
Nodes (0): 

### Community 17 - "Collapsible Component"
Cohesion: 1.0
Nodes (0): 

### Community 18 - "Theme Constants"
Cohesion: 1.0
Nodes (0): 

### Community 19 - "Color Scheme Hook"
Cohesion: 1.0
Nodes (0): 

## Knowledge Gaps
- **8 isolated node(s):** `Expo`, `create-expo-app`, `Expo Go`, `File-based Routing`, `Partial React Logo` (+3 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `Modal Screen`** (2 nodes): `modal.tsx`, `ModalScreen()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Haptic Feedback`** (2 nodes): `haptic-tab.tsx`, `HapticTab()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Hello Wave Component`** (2 nodes): `hello-wave.tsx`, `HelloWave()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `iOS Icon Symbols`** (2 nodes): `icon-symbol.ios.tsx`, `IconSymbol()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Universal Icon Symbols`** (2 nodes): `icon-symbol.tsx`, `IconSymbol()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Project Reset Script`** (2 nodes): `moveDirectories()`, `reset-project.js`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Detection Script`** (1 nodes): `detect_script.py`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `ESLint Configuration`** (1 nodes): `eslint.config.js`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Expo Environment Types`** (1 nodes): `expo-env.d.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Explore Tab`** (1 nodes): `explore.tsx`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Index Tab`** (1 nodes): `index.tsx`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Tabs Layout`** (1 nodes): `_layout.tsx`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Collapsible Component`** (1 nodes): `collapsible.tsx`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Theme Constants`** (1 nodes): `theme.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Color Scheme Hook`** (1 nodes): `use-color-scheme.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Are the 4 inferred relationships involving `useThemeColor()` (e.g. with `ParallaxScrollView()` and `ThemedText()`) actually correct?**
  _`useThemeColor()` has 4 INFERRED edges - model-reasoned connections that need verification._
- **Are the 3 inferred relationships involving `useColorScheme()` (e.g. with `RootLayout()` and `ParallaxScrollView()`) actually correct?**
  _`useColorScheme()` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Are the 4 inferred relationships involving `Android Icon Foreground` (e.g. with `App Icon` and `Android Icon Monochrome`) actually correct?**
  _`Android Icon Foreground` has 4 INFERRED edges - model-reasoned connections that need verification._
- **Are the 4 inferred relationships involving `Chevron Logo Design Concept` (e.g. with `App Icon` and `Android Icon Foreground`) actually correct?**
  _`Chevron Logo Design Concept` has 4 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Expo`, `create-expo-app`, `Expo Go` to the rest of the system?**
  _8 weakly-connected nodes found - possible documentation gaps or missing edges._