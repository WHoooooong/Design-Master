# Design Review Research

This note captures the recurring principles behind professional interface review for `design-master`.

## Source-backed findings

### 1. Strong design review starts with platform fit, not isolated visuals

Apple's Human Interface Guidelines center layout, navigation, typography, and color around clarity, legibility, and platform-appropriate behavior.
Fluent 2 explicitly says experiences should feel natural on every platform and should adapt to the device and familiar native patterns.

Practical implication:
- review whether the screen matches the device and interaction context before debating style
- do not critique a desktop control model as if it were a mobile screen, or vice versa

### 2. Hierarchy is built through typography, layout, and restraint together

Apple's typography guidance emphasizes legibility, a clear information hierarchy, and limiting the number of typefaces.
Material 3's type scale treats text styles as reusable semantic roles rather than one-off styling.
Fluent typography guidance emphasizes clear typographic hierarchy, sentence case, and restrained alignment choices.

Practical implication:
- audit heading levels, body scale, contrast of emphasis, and visual scan speed
- flag when too many sizes, weights, or alignments compete at once

### 3. Color should be semantic, consistent, and contrast-aware

Apple advises using color consistently, especially when communicating meaning like status or interactivity.
Material 3 uses explicit color roles and tokenized pairings so accent, surface, and foreground colors stay coherent and accessible.
Fluent design tokens separate raw values from semantic usage.

Practical implication:
- review whether color is acting as a system or only as decoration
- distinguish brand color from action color, status color, and surface color
- watch for contrast failures and meaning conveyed by color alone

### 4. Layout quality is really about rhythm, grouping, and responsive behavior

Apple's layout guidance treats placement and organization as part of meaning, not just aesthetics.
Fluent's layout guidance uses a four-pixel rhythm and recommends responsive reflow and selective show-or-hide behavior depending on screen size.

Practical implication:
- review grid discipline, spacing rhythm, grouping logic, and whether the composition survives smaller or larger screens
- call out both overcrowding and empty space that lacks purpose

### 5. Mature interfaces behave like systems, not handmade screens

Fluent and Material both operationalize design through tokens and semantic roles.
This means reusable UI quality depends on consistent primitives for color, spacing, radius, elevation, and type.

Practical implication:
- look for token drift, inconsistent radii, mismatched shadow logic, and state treatment that changes from component to component
- treat these as system debt, not surface polish

### 6. Accessibility is not a separate pass at the end

Apple ties accessibility directly to readable sizes, contrast, and not relying on a single way to communicate information.
Material 3 explicitly connects color roles to accessible pairings and minimum contrast rules.

Practical implication:
- check legibility, emphasis, contrast, state clarity, and touch/click target reasoning during the main review
- flag screens that are elegant only under perfect conditions

## Review vocabulary to prefer

Use language like:
- information hierarchy
- scan path
- visual rhythm
- semantic color
- affordance
- platform fit
- token drift
- state clarity
- interaction debt
- component consistency
- density management
- visual center of gravity

Avoid reducing critique to:
- looks nicer
- feels modern
- more premium
- cleaner somehow

## Default review order

1. platform and task fit
2. information hierarchy
3. layout and spacing rhythm
4. typography
5. color semantics
6. component consistency
7. interaction states
8. accessibility resilience
9. optimization direction

## Sources

- Apple Human Interface Guidelines: Color  
  https://developer.apple.com/design/human-interface-guidelines/color
- Apple Human Interface Guidelines: Typography  
  https://developer.apple.com/design/human-interface-guidelines/typography
- Apple Human Interface Guidelines: Layout  
  https://developer.apple.com/design/human-interface-guidelines/layout
- Apple Human Interface Guidelines: Navigation and search  
  https://developer.apple.com/design/human-interface-guidelines/navigation-and-search
- Fluent 2: Design principles  
  https://fluent2.microsoft.design/design-principles
- Fluent 2: Layout  
  https://fluent2.microsoft.design/layout
- Fluent 2: Typography  
  https://fluent2.microsoft.design/typography
- Fluent 2: Design tokens  
  https://fluent2.microsoft.design/design-tokens
- Android Developers: Material 3 color roles and tokens  
  https://developer.android.com/design/ui/wear/guides/styles/color/roles-tokens
- Android Developers: Material 3 typography  
  https://developer.android.com/reference/kotlin/androidx/compose/material3/Typography
- Android Developers: Material 3 theming and dynamic color  
  https://developer.android.com/develop/ui/compose/designsystems/material2-material3
