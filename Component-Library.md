Here is a schematic of different Svelte Components and their purposes


#### Component Library
```
src/lib
├── index.ts
├── logic
│  ├── Conjunction.svelte
│  ├── Disjunction.svelte
│  └── Implication.svelte
├── mathjax
│  └── mathjax.svelte.ts
├── Nav.svelte
├── ReferenceEntry.svelte
└── SideMenu.svelte
```

SideMenu
- The SideMenu of the application

ReferenceEntry
- Each Entry in the Sidebar Reference

mathjax
- directory for housing mathjax abstractions and setup.

logic
- directory for housing logic display components