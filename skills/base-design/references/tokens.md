# Predicting tokens

Every token gets a value and a source. The strongest source wins; the type's defaults fill only what no source decides.

## Sources, strongest first

1. **An existing design system or style guide:** copy its values exactly.
2. **Existing code:** CSS variables, the Tailwind theme, the live site's computed styles. Code beats screenshots.
3. **Brand material:** the logo (exact colours from the vector file), a brand guide, signage, photos of the premises or product.
4. **The client's words** from the plan or the grilling.
5. **The audience,** below: it adjusts size, contrast, density and targets on top of whatever the sources chose.
6. **The type's defaults,** below.

## The families

| Family | Predict | Typical source |
| --- | --- | --- |
| Colour | Roles, not hues: ground, surface, text, muted text, border, primary, accent, success, warning, error. Light and dark when both apply. | Logo and signage for primary and accent; the type for the rest |
| Type | One face for almost everything, a mono only where it earns it (code, a wordmark), and a scale of 5–7 styles | The logo's letterforms, the brand guide, the type's bias |
| Spacing | A base (4px or 8px) and 4–6 steps | The type's density |
| Radius | 3 steps | The logo's corners, the type |
| Border and shadow | Hairlines or elevation, and which surfaces get which | The type |
| Motion | One curve and 2–3 durations | The type |

Pick a face for this brand and type. Inter, and a cream ground with a serif display, are where an AI lands by default: choose them only when a source points there.

## Tokens are a contract

Components read roles, never values, so a second theme or a second brand is a new `tokens.json` and nothing else.

- Every colour, face, radius, shadow and duration a component uses is a token. A hex value or a font name inside a component is a bug.
- Name tokens by role (`primary`, `surface`, `radius-control`), never by look (`blue-600`, `rounded-lg`).
- A brand that needs a different shape, not only a different colour, changes the shape tokens (radius, border, the display face), not the components.
- A choice that changes many components at once, such as density or a heavier or lighter style, is a token too, so every component reads it from the same place.

## Bias by type

| Type | Colour | Type and space | Shape and motion |
| --- | --- | --- | --- |
| Website, local business | From the logo and premises, the logo colour clearly present | Sturdy, legible at a glance; generous | Modest radii; motion only on scroll reveals |
| Website, services or marketing | Near-neutral, one signature move; colour from the work | One confident face; generous whitespace | Tight radii; one curve, ~0.5s reveals |
| Web app, consumer | A bolder accent for "live" or the primary action; dark allowed | Bold, tight headlines | Larger radii; motion with meaning |
| Web app, platform | The landing's palette, quieter inside the app | Landing generous, app denser | Shared radii across both |
| Internal tool | One accent; state colours as grounds | Compact (4px base), tabular figures | Small radii; 60–150ms feedback only |

## Adjust for the audience

The main audience from the README shifts the set; when audiences differ, the least comfortable one decides.

| Audience trait | Shift |
| --- | --- |
| Older readers, or low comfort with technology | Body text 18px or more, contrast toward 7:1, generous spacing, 48px targets, fewer and plainer type styles |
| Phone outdoors or on the move | Higher contrast, larger targets, the main action within thumb reach |
| A desk all day, the same tasks often | Denser spacing, smaller type steps, keyboard focus styles that stand out |
| Technical (developers, engineers) | Mono and code styling may carry meaning; density is welcome |
| Non-technical buyers judging a supplier | Warm, legible type over technical style; no mono or terminal looks |

Record the shift in the token's `usage` note ("18px: main audience is 45+ car owners").

## Checks before showing

- Text pairs pass 4.5:1 in every theme (3:1 from 24px, borders, focus rings, icons).
- Colours that must be told apart also differ in lightness.
- Every token has a source, or is marked as a type default.
- The set fits the type: no 36px card radius on an internal tool, no 4px density on a local-shop site.
- The set fits the main audience: body size, contrast and targets match its row above.
- Nothing a component needs is missing from the set: swapping in another `tokens.json` changes the whole look.
