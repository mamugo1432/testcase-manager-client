# Graph Report - testcase-manager  (2026-12-30)

## Corpus Check
- 13 files · ~3,333 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 1 file(s) not represented in the graph (top: (none) 1)

## Summary
- 106 nodes · 125 edges · 18 communities (9 shown, 9 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `6dd8cd09`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- compilerOptions
- compilerOptions
- App.tsx
- eslint.config.js
- package.json
- devDependencies
- vite
- scripts
- React + TypeScript + Vite
- opencode.json
- tsconfig.json
- AGENTS.md
- eslint-plugin-react-hooks
- eslint-plugin-react-refresh
- globals
- @types/react@^19.3.4
- @types/react-dom@^19.3.0
- @vitejs/devtools@^0.9.2

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 18 edges
2. `compilerOptions` - 15 edges
3. `scripts` - 5 edges
4. `react` - 4 edges
5. `react-dom` - 3 edges
6. `@eslint/js` - 3 edges
7. `@vitejs/plugin-react` - 3 edges
8. `eslint` - 3 edges
9. `eslint-plugin-react-hooks` - 3 edges
10. `eslint-plugin-react-refresh` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (18 total, 9 thin omitted)

### Community 0 - "compilerOptions"
Cohesion: 0.10
Nodes (19): compilerOptions, allowArbitraryExtensions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+11 more)

### Community 1 - "compilerOptions"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 2 - "App.tsx"
Cohesion: 0.19
Nodes (6): dependencies, react@^19.3.1, react-dom@^19.3.1, react, react-dom, App()

### Community 3 - "eslint.config.js"
Cohesion: 0.29
Nodes (6): eslint@^10.17.0, @eslint/js@^10.0.1, typescript-eslint@^8.76.0, eslint, @eslint/js, typescript-eslint

### Community 4 - "package.json"
Cohesion: 0.29
Nodes (6): @vitejs/devtools-rolldown@^0.9.2, name, private, type, version, @vitejs/devtools-rolldown

### Community 5 - "devDependencies"
Cohesion: 0.29
Nodes (7): devDependencies, @types/node@^26.6.12, typescript@~6.0.3, @vitejs/devtools-vite@^0.9.2, @types/node, typescript, @vitejs/devtools-vite

### Community 6 - "vite"
Cohesion: 0.40
Nodes (4): vite@^8.4.5, @vitejs/plugin-react@^6.3.1, vite, @vitejs/plugin-react

### Community 7 - "scripts"
Cohesion: 0.40
Nodes (5): scripts, build, dev, lint, preview

### Community 8 - "React + TypeScript + Vite"
Cohesion: 0.40
Nodes (4): Expanding the ESLint configuration, React Compiler, React + TypeScript + Vite, testcase-manager-client

## Knowledge Gaps
- **9 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `devDependencies` to `eslint.config.js`, `package.json`, `vite`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`, `globals`, `@types/react@^19.3.4`, `@types/react-dom@^19.3.0`, `@vitejs/devtools@^0.9.2`?**
  _High betweenness centrality (0.078) - this node is a cross-community bridge._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.1 - nodes in this community are weakly interconnected._
- **Why does `react` connect `App.tsx` to `package.json`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._
- **Why does `scripts` connect `scripts` to `package.json`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._