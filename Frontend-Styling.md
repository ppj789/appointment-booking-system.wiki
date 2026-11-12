# Frontend Styling

The Angular frontend uses mobile-first composition with centralized design decisions and locally owned component layout.

## Sources of truth

| Concern                          | Location                                | Responsibility                                                                        |
| -------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------- |
| Material theme and design tokens | `frontend/src/_theme.scss`              | Brand colours, typography, surfaces, shape, spacing, and content width                |
| Responsive boundaries            | `frontend/src/styles/_breakpoints.scss` | Shared `medium-up` and `expanded-up` Sass mixins                                      |
| Document defaults                | `frontend/src/styles.scss`              | Page background, base typography, focus treatment, and repeated page/card composition |
| Component styles                 | Component `.scss` files                 | Layout and presentation unique to that component                                      |
| Repeated presentation            | `frontend/src/app/shared/ui/`           | Reusable Material-based UI introduced when more than one feature needs it             |

Feature styles use semantic tokens such as `--app-color-primary` and `--app-color-muted`; they do not repeat literal brand colours. Changing the palette in `_theme.scss` updates Angular Material and application-owned presentation together.

## Colour direction

The implemented visual direction is deliberately restrained:

- White is the primary surface colour.
- Blue identifies the brand, navigation, and primary actions.
- Pale blue separates the application from white content surfaces.
- Error colours remain semantic rather than being replaced with brand blue.

The login page applies this direction as one focused white sign-in card on the pale-blue page background. All palette values remain centralized in `_theme.scss`; the login component references semantic tokens rather than owning a separate palette.

Typography uses a locally available system stack led by Segoe UI. This provides softer, more comfortable letterforms without adding a remote font request or bundled font asset, and Angular Material plus application-owned text use the same centralized family.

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
- A component moves to `shared/ui/` when multiple routes require the same presentation and behaviour.
- Shared components consume theme tokens and Angular Material rather than exposing a separate visual language.

The authenticated shell now uses shared loading, error, and empty states. Login and sign-out failures present the backend's safe message and correlation reference through the same error component; feature pages use the same empty-state presentation instead of inventing screen-specific variants.

## Tables

Features do not independently style raw tables. The first concrete table requirement establishes shared `.app-data-table` and `.app-secondary-value` presentation in `styles.scss`; the Staff-management feature supplies only its column and action layout. Loading, error, and empty presentation reuse the existing shared UI states.

The Staff list uses an Angular Material table at expanded widths and equivalent semantic cards on small screens, avoiding page-level horizontal scrolling. A generic configurable table component is still deferred until a second feature proves which behaviour is genuinely reusable; this avoids an abstraction based on one dataset.
