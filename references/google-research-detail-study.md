# Google research-site detail study for Research-Lab Editorial

This reference learns detailed media behavior from Google Research, Google DeepMind, Google Design, and related public design documentation. It focuses on image states, crop behavior, loading stability, and interaction detail. Measurements from third-party extraction are observations for Agere, not official Agere tokens or universal requirements.

## How to use the measurements

Treat the observations in three levels.

- **Invariant relationships** preserve readable media, stable boxes, attached captions, and clear state meaning.
- **Strong defaults** include reserved image space, explicit focal points, local hover changes, and stable card boundaries.
- **Starting values** include container width, gutter size, grid count, and hover scale. Adapt them to the product's existing system and the content.

Before choosing a media state, ask what the user needs from the image. A research artifact may need stable comparison. A product image may need a focused reveal. A portrait may need a protected focal point. A decorative image may use motion for atmosphere. The state meaning comes before the transition value.

## Google Research

Learning sources: [Google Research](https://research.google/), [Research areas](https://www.research.google/research-areas/), and [an independent measured layout study](https://www.designmdpro.app/websites/google-research)

Useful detail patterns

- The measured layout uses a centered container around 1296px with 24px gutters and a 12-column grid. Treat this as one desktop reference, not a required token set.
- Feature cards occupy a small number of columns on desktop and collapse to the full width on smaller screens.
- Images keep a stable frame while the surrounding text changes density.
- Resting cards use hairlines and white space. Interaction can introduce a border or shadow change, while the resting state remains calm.
- Image, title, metadata, and action share alignment anchors.

Agere translation

- Reserve the media box before loading the asset.
- Choose `cover` for editorial photography and `contain` for diagrams, screenshots, charts, or research artifacts.
- Set the focal point explicitly when the crop changes across breakpoints.
- Keep hover transforms local and small. A 1.02–1.04 scale range is one useful starting range, while the card boundary and text anchors remain stable.
- Use a placeholder that preserves the final aspect ratio. A loading effect should live inside the box rather than changing the page layout.

The measured values are starting points. Preserve the media's meaning and the card's anchors when another scale or transition better fits the content.

## Google DeepMind

Learning sources: [Google DeepMind research](https://deepmind.google/research/), [Google DeepMind publications](https://deepmind.google/research/publications/), and [Google DeepMind projects](https://deepmind.google/research/projects/)

Useful detail patterns

- Breakthrough cards use media as evidence, then place a short interpretation beside or below it.
- News exposes date and category metadata in a predictable position.
- Publications use denser lists and retrieval patterns than project showcases.
- Project media frames remain consistent while the subject matter changes across games, robotics, science, and geography.

Agere translation

- Use different motion intensity for a showcase card, a news card, and a publication row.
- Keep metadata fixed while media changes. Avoid shifting labels when an image enters or leaves.
- Reveal a caption or explanatory label from the image edge rather than from an unrelated direction.
- Keep publication filtering and pagination stable. Use motion to confirm selection, not to move the entire list.

## Google Design and Research@

Learning sources: [Google Design](https://design.google/about) and [Google Research@ case study](https://jjmdjr.com/google-research-brandevent/)

Useful detail patterns

- Editorial content can show speculation, work in progress, and finished work through different media treatments.
- Research artifacts stay legible while hand-drawn marks, layered imagery, and dynamic type provide energy around them.
- Visual annotations work when they point to a real object or relationship.

Agere translation

- Animate the annotation, crop, or surrounding layer while keeping the artifact stable.
- Let unfinished work use a looser reveal or handoff, then settle into an exact caption and label.
- Avoid animating the evidence itself when the motion would make comparison harder.

## Media state rules

### Rest

Show the complete image or artifact at the intended crop. Keep the focal point stable and do not add ambient movement to a reading surface.

### Hover or preview

Use one local change, such as a slight crop shift, border emphasis, label reveal, or a small scale. The 1.02–1.04 range is optional. Keep the text anchor and card boundary fixed.

### Loading

Reserve the final aspect ratio. Use a quiet surface, low-amplitude shimmer, or progressive reveal inside the media box. Keep the loader from changing the height of the page.

### Expanded

Let the media grow from its existing edge or frame. Preserve the relationship to its title and caption. If the expanded view becomes a lightbox, move focus into it and provide a clear close action.

### Error

Keep the reserved box and replace the missing media with a readable explanation, retry action, or text alternative. Do not collapse the card and make the surrounding content jump.

### Reduced motion

Use the final crop, final label, and final state immediately. Replace pan, zoom, and reveal with a border, icon, caption, or persistent position change.

## Detail review

- The image box has a defined aspect ratio before the asset loads.
- `cover` and `contain` are chosen by content meaning.
- The focal point is intentional at every breakpoint.
- Hover, loading, expanded, error, and reduced-motion states preserve the same layout anchors.
- Captions and metadata remain attached to the image or result they qualify.
- The interaction changes one local property before adding more motion.
