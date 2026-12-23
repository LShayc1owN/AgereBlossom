---
name: agere-blossom
description: Shape Agere's dynamic design language when a product, website, or interactive surface needs bold color, expressive transitions, responsive states, and a sense of visual growth. Use for color systems, motion, interaction feedback, media treatment, and cross-surface visual behavior. Pair with agere-boom when the composition also needs a high-impact layout.
license: MIT
metadata:
  short-description: Give Agere interfaces a bold dynamic language
---

# AgereBlossom

AgereBlossom describes how an Agere surface changes over time. It gives color, media, components, and interaction states a shared behavior so the interface feels active and expressive instead of static.

## Design stance

> 设计其实最需要的不是约束，而是约束之前的考虑，应该引导模型往哪个方向去想。

Design guidance should lead the model toward the right questions before it gives the model fixed answers. AgereBlossom first considers what changed, what must remain stable, what the user needs to know next, and which visual property can express that change. Color, geometry, crop, and motion are chosen after that reasoning.

Blossom means that a contained state can open into a more visible state. The change should be observable and purposeful. It may happen through color, scale, position, crop, opacity, shape, or a combination of these.

## Use it for

- Product and website visual language
- Color roles, themes, gradients, image treatment, texture, and shape language
- Hover, press, focus, loading, reveal, completion, and error states
- Page transitions, component motion, and scroll-based staging
- Responsive behavior that changes when the viewport or user input changes
- Brand-level guidance that must work across several surfaces

Use [references/research-lab-editorial-study.md](references/research-lab-editorial-study.md) when calibrating the historical learning material or explaining why the dynamic language uses themes and state changes. Use [references/adjacent-reference-study.md](references/adjacent-reference-study.md) when the surface needs editorial-media, research-publication, geometric, or implementation-discipline references. Use [references/google-research-detail-study.md](references/google-research-detail-study.md) when image loading, cropping, media states, or detailed alignment behavior needs guidance. Use [references/typography-study.md](references/typography-study.md) when font roles, variable font behavior, or animated type needs detailed guidance. Use [references/mode-motion.md](references/mode-motion.md) when the surface has a product marketing, showcase, documentation, or long-form research purpose. Use [references/visual-state-matrix.md](references/visual-state-matrix.md) when a surface has many interactive, system, or content states.

## Think before styling

Begin with design questions instead of immediately choosing a color, transition, geometry, image ratio, or duration.

- What changed for the user, and how important is that change?
- Is the state communicating availability, attention, progress, result, risk, or atmosphere?
- What must stay readable and anchored while the state changes?
- Which visual property best expresses the change, such as color, position, crop, scale, border, label, or motion?
- Is the expressive treatment carrying information or only creating mood?
- What should the user be able to do next?
- Which reference family shares the same state or interaction problem, rather than merely a similar visual mood?

Only after answering those questions should the skill choose a color role, geometry, transition, or duration. State the reasoning before the value. Explain what the value communicates and what should happen when motion, color, or the reference style is unavailable.

## Flexible reference use

References provide options and evidence. They do not form one combined token set.

Use this thinking order when references conflict.

1. Understand the user intent and the actual state or content.
2. Identify the information that needs to change and the information that must remain stable.
3. Check existing product, brand, platform, accessibility, responsive, and implementation context.
4. Select the page mode and reference family that best match the state problem.
5. Choose a default treatment and name the tradeoff.
6. Keep alternative treatments available when the context changes.

Preserve state meaning, focus, reading position, and stable layout before matching a measured value. Scale reference values with viewport, typeface, language, content length, device behavior, and existing tokens. A value is useful when it supports the reasoning behind the state change.

## What makes a surface Blossom

Every expressive surface needs three layers.

- **Rest** is the quiet, readable state before interaction.
- **Change** is the visible response to an input, event, or transition.
- **Settle** is the stable result after the change, with the new state easy to understand.

If a surface is always moving, the user cannot tell what changed. If a change has no stable result, it is decoration rather than design language.

## Visual state grammar

Name the state before choosing its color or animation. A state should tell the user what is happening, what can be done, and what will remain after the feedback ends.

| State | User meaning | Primary signal | Motion rule | Stable requirement |
| --- | --- | --- | --- | --- |
| Rest | Nothing needs attention | Quiet surface and normal hierarchy | No continuous motion | Content and controls remain fully readable |
| Ready | An action is available | Signal color, affordance, or clear control shape | Small entrance or idle cue only when useful | The action remains discoverable without motion |
| Hover or preview | The pointer is inspecting an option | Local contrast, crop, border, or label | Quick local response | Touch and keyboard receive an equivalent state |
| Focus | Keyboard or assistive navigation is here | Persistent ring, field, underline, or shape change | No disappearing focus signal | Focus must remain visible until it moves |
| Press or commit | The user is activating an action | Compression, inversion, fill, or direct label change | Immediate response, then settle | The action result must be clear even if motion is disabled |
| Loading | Work has started and the result is unknown | Progress label, placeholder, or bounded signal | One directional or looping indicator | Never imply completion before it happens |
| Progress | Work is advancing | Measured bar, count, stage, or changing geometry | Movement follows actual progress when possible | Current progress and remaining work are readable |
| Success or complete | The requested result is available | Stable confirmation, open field, check, or result content | One arrival transition, then stop | The result and next action remain visible |
| Warning | The user should pause or review | Warm contrast, icon, label, and local boundary | Emphasis may enter once | The reason and safe next action are explicit |
| Error or recovery | Something failed or needs correction | Strong boundary, message, and recovery action | Avoid theatrical shaking or repeated alarm | The cause and recovery path are readable |
| Empty or invitation | There is no content yet | Quiet field plus one clear invitation | Reveal the invitation once if needed | The user knows what creates the first content |
| Disabled or unavailable | The action cannot be used now | Reduced emphasis plus explanation where useful | No attention-seeking motion | It remains legible and its reason is available |
| Transition | The user is moving between related contexts | Shared color, shape, label, or axis | Carry one relationship from source to destination | Orientation survives the change |

### State priority

Apply state signals in this order when several states overlap.

1. Error, warning, or safety information
2. Keyboard focus and current input target
3. Progress or loading information
4. Success or completion confirmation
5. Hover, preview, or ambient expression

An ambient Blossom treatment never hides focus, progress, error recovery, or the current task. A component may be loading while focused. In that case, preserve focus and add the loading signal locally.

### State change budget

For one component, choose one primary change and one supporting change. Examples include fill plus label, border plus icon, scale plus opacity, or crop plus position. Keep the state readable when either motion or color is removed.

Do not let a state change alter layout unexpectedly unless the user has explicitly opened, expanded, or completed something. Preserve the anchor, then change the signal around it.

## Color system

### Assign roles before choosing colors

Define the roles that the surface needs. A useful starting set is base, text, quiet, signal, active, inverse, and data. Add a role only when it communicates something different.

Use saturated colors as signals with a job. One color may identify an active product area, another may mark an event, and another may distinguish a special state. Keep neutral surfaces available so the signal can register.

### Build themes as related ranges

For a page, product, or major section, define a light, mid, and dark version of its theme. Test text and control states at each level. A theme should feel like one world with different depths, rather than three unrelated swatches.

Use one theme per context when the product has several areas. A vivid system becomes more coherent when colors identify context instead of appearing everywhere at once.

### Preserve meaning and contrast

Do not communicate a state with color alone. Pair color with at least one suitable change in label, icon, position, border, scale, or motion. Verify text, controls, focus indicators, and disabled states against their actual surfaces.

### Build collision geometry

When the design needs the high-saturation geometric feeling associated with Agere's historical references, use a small vocabulary of simple forms.

- **Bit** is a square or short rectangle that can stack, tile, count, or radiate.
- **Ring** is a circular arrangement that can open, rotate, expand, or reorganize.
- **Signal** is a bar, line, wave, or gradient that shows direction, flow, or activity.
- **Field** is a large flat color region that gives the other forms a place to register.
- **Window** is a crop, frame, or aperture that reveals only part of a larger system.

Choose one form as the identity carrier and one as a supporting form. Combine two contrasting hues with one anchor color, then test the result on a quiet surface. Collision comes from the relationship between forms, scale, and color roles. It does not require adding more objects.

Good collisions have a readable origin and a stable result. A ring can gather from scattered bits, a signal can pass through a field, or a window can open to reveal a new color layer. Avoid random spinning shapes, decorative particles, and continuous background movement that has no relationship to the content.

The strongest reference cluster appears across the 2020 gradient-led site, the 2022 product and brand system, and later geometric experiments. Treat these as related ingredients. Do not describe them as one exact public homepage style.

## Unified selection framework

Choose dynamic intensity after identifying the page job and information density.

1. **Name the page job** as product marketing, showcase, documentation, or long-form research.
2. **Choose the resting surface** before choosing the animation. This is where the user reads, searches, compares, or acts.
3. **Assign the signal** to a product state, section change, evidence relationship, or visual thesis.
4. **Choose one geometry carrier** and one supporting motion. Do not animate every layer.
5. **Define the settled result** and its reduced-motion version.
6. **Review the page without motion** and confirm that the information hierarchy survives.

| Page job | Information density | Blossom intensity | Useful dynamic treatment | Keep stable |
| --- | --- | --- | --- | --- |
| Product marketing | Medium to high | Medium | Responsive demo, comparison, progress, availability, and CTA feedback | Product explanation, proof copy, safety, and pricing |
| Showcase | Low to medium | High | Geometric expansion, staged reveal, spatial handoff, and media transformation | Orientation, progress cue, and final statement |
| Documentation | High | Low | Focus, copy confirmation, expansion, validation, and local loading | Navigation, search, code, tables, and reading position |
| Long-form research | High | Low to medium | Evidence reveal, chart state change, and figure emphasis | Paragraph flow, captions, and written explanation |

Use a collision geometry system when it supports the page's content or state. The geometric event should carry identity or information, then settle so the user can continue.

## Motion system

### Use a repeatable state sequence

For each animated element, define a stable sequence.

1. **Rest** keeps the element readable and anchored.
2. **Respond** acknowledges the user's input or the system event.
3. **Expand** reveals the new relationship, information, or emphasis.
4. **Settle** leaves the user with a predictable final state.

Not every interaction needs all four steps. A button may only respond and settle. A new panel may rest, respond, expand, and settle.

### Choose one main movement

Use one primary motion dimension for a component and one supporting treatment when needed. Examples include width with opacity, position with color, or crop with scale. Avoid combining bounce, blur, rotation, parallax, and gradient travel without a clear reason.

Use the following as starting ranges, then adjust to the product's real content and platform.

- Micro feedback can begin around 120–180ms.
- Component changes can begin around 200–360ms.
- Section transitions can begin around 400–800ms when the user needs to follow a larger change.

The numbers are starting points, not a requirement. A slower transition needs a clear visual destination and must not delay a task.

### Use motion to carry information

- Enter reveals where new content came from.
- Respond confirms an input immediately.
- Progress shows that work is advancing.
- Complete makes a finished state distinct.
- Transition preserves orientation between related surfaces.

If the motion is removed, the user should still receive the same information through the resting result, labels, and state styling.

## Media and active visuals

Images, illustrations, gradients, textures, and data visuals can crop, pan, reveal, or change emphasis in response to context. Treat them as part of the information hierarchy.

Prefer human, specific, imperfect, or materially grounded imagery when the product needs warmth. Avoid generic robot imagery and empty futuristic decoration. When using an abstract signal, connect its shape, speed, or color to actual product activity.

For data or agent activity visuals, keep the data accurate and readable. Use saturated color to highlight a relationship or current value, then return to quieter tones for the rest of the chart.

## Motion by page mode

The same AgereBlossom language should change intensity according to the page's job.

### Product marketing

- Use motion to move attention from promise to proof to action.
- Let demos, comparisons, and product states respond quickly enough to feel usable.
- Animate evidence when the movement explains the product. Keep copy and CTA movement short and predictable.
- Use completion or availability states to make the next action unmistakable.

Do not make the reader wait through a cinematic intro before they can understand or try the product.

### Showcase and design philosophy

- Use longer transitions, staged reveals, image crops, and spatial changes when the experience itself is the subject.
- Let one visual state hand off to the next through a clear origin or shared shape.
- Use a progress cue, persistent label, or stable navigation when scroll controls a sequence.
- Allow the final state to hold long enough to be understood before the next change begins.

The motion may be expressive here, but every sequence still needs a readable destination.

### Documentation and learning

- Keep navigation, search, code, tables, and examples stable while the reader works.
- Use motion for focus, expansion, copy confirmation, loading, validation, and local state changes.
- Avoid scroll hijacking, automatic carousels, and transitions that move the reading surface.
- Use subtle color and border changes to distinguish the current section, selected example, or warning.

The page should feel responsive and alive without asking the reader to watch it.

### Long-form research or article

- Reveal figures, captions, and interactive evidence when they become relevant to the argument.
- Keep paragraph flow stable and avoid moving text after it has entered the reading position.
- Use a consistent transition between experiment states, chart states, or media variants.
- Provide a static explanation when a demo, video, or chart cannot run.

## Accessibility and fallbacks

- Respect reduced-motion settings and keep the final state available immediately.
- Keep keyboard focus visible through a shape, border, position, or other persistent cue.
- Make touch feedback clear without relying on hover.
- Avoid continuous motion behind text or controls.
- Preserve equivalent meaning when color, blur, or motion is unavailable.
- Check narrow screens, high contrast, large text, and slow devices.

## Working method

1. Describe the desired feeling in observable terms such as vivid, quick, warm, strange, or energetic.
2. Define the color roles, theme range, neutral surfaces, and contrast checks.
3. List the important states and the information that changes between them.
4. Choose a small motion vocabulary for response, expansion, progress, completion, and transition.
5. Define the static fallback and reduced-motion result for every animated treatment.
6. Implement the behavior in the product's actual interaction layer.
7. Test pointer, keyboard, touch, narrow-screen, reduced-motion, and high-contrast conditions.

When giving a design recommendation, make the rest state, trigger, main movement, final state, color roles, and fallback explicit.

## Quality bar

- Motion communicates a state, relationship, or response.
- Saturated color has a clear role and does not destroy text or control contrast.
- The surface feels alive while the user can still predict what will happen.
- Reduced-motion users receive equivalent information and feedback.
- The same visual language can be recognized across pages and components.
- The interface has a quiet resting state so moments of change feel meaningful.

## Avoid

- Animation that exists only to demonstrate technical ability
- Continuous motion behind text or controls
- Color changes without a label, shape, position, or other supporting signal
- A rainbow palette with no role assignments
- Reproducing external brand colors, logos, exact graphics, or historical pages
- Treating AgereBlossom as a typography and grid skill. High-impact composition belongs to AgereBoom.
