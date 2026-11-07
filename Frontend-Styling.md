# Frontend Styling

The Angular frontend uses mobile-first composition with centralized design decisions and locally owned component layout.

## Sources of truth

| Concern                          | Location                                | Responsibility                                                            |
| -------------------------------- | --------------------------------------- | ------------------------------------------------------------------------- |
| Material theme and design tokens | `frontend/src/_theme.scss`              | Brand colours, typography, surfaces, shape, spacing, and content width    |
| Responsive boundaries            | `frontend/src/styles/_breakpoints.scss` | Shared `medium-up` and `expanded-up` Sass mixins                          |
| Document defaults                | `frontend/src/styles.scss`              | Page background, base typography, box sizing, and focus treatment         |
| Component styles                 | Component `.scss` files                 | Layout and presentation unique to that component                          |
| Repeated presentation            | `frontend/src/app/shared/ui/`           | Reusable Material-based UI introduced when more than one feature needs it |

Feature styles use semantic tokens such as `--app-color-primary` and `--app-color-muted`; they do not repeat literal brand colours. Changing the palette in `_theme.scss` updates Angular Material and application-owned presentation together.

## Mobile-first layout

The smallest layout is the default. Larger arrangements are added with shared mixins:

```scss
@use "breakpoints";

.example-grid {
  display: grid;
  grid-template-columns: 1fr;
}

@include breakpoints.expanded-up {
  .example-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

The current boundaries are:

- Medium: `600px` and wider.
- Expanded: `840px` and wider.

CSS media queries are used for presentation changes. Angular CDK `BreakpointObserver` should be introduced only when TypeScript behaviour—not merely layout—must react to the viewport.

## Component composition

Standalone Angular components remain composable. A routed journey imports feature components and shared UI directly rather than relying on a global component module.

- Feature-specific presentation remains inside the owning feature.
- Application shell and navigation remain under `layout/`.
- A component moves to `shared/ui/` after at least two real consumers require the same presentation and behaviour.
- Shared components consume theme tokens and Angular Material rather than exposing a separate visual language.

## Tables

Features should not independently style raw tables. When the first reusable data-table requirement is implemented, a Material-based table component will be added under `shared/ui/`. It will own common header, cell spacing, loading, empty, pagination, accessibility, and responsive behaviour. Features will provide data and column definitions without creating competing table designs.

No generic table component is created before those requirements exist; this avoids an abstraction based on guesses rather than product behaviour.
