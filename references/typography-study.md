# Typography behavior for Research-Lab Editorial

Typography participates in Blossom when its behavior changes with context or state. The type system should stay recognizable while making room for hierarchy, focus, progress, and expression.

## Learning references

- [Google Sans Flex](https://design.google/library/google-sans-flex-font) shows how weight, width, optical size, slant, grade, and roundedness can become controlled axes for context and state.
- [The Verge's Poly Sans announcement](https://ios.im/archives/9572.html) shows how ink traps and a coordinated display/body family can create a brand detail without changing every component.
- [OpenAI 2022 typography guidance](https://archive.area17.com/directory/2023_openai/36_brand-guidelines.pdf#page=59) keeps the number of weights limited and reserves mono treatment for technical content.
- [Google DeepMind type case study](https://pim.dev/work/google-deepmind/) uses serif and sans roles to distinguish rigor from accessible product communication.

## Think before animating type

Ask these questions.

- Is the type changing because the content changed, because the user focused it, or because the page wants to express mood?
- Does the change help the reader understand a state or relationship?
- Which typographic property can carry the change with the least disruption, such as weight, width, color, grade, opacity, or line wrapping?
- What must remain anchored so the reading position does not move unexpectedly?
- Does the type need to work in translation, large text, high contrast, or reduced motion?

Use one primary typographic change and one supporting change. A label can change weight and color together. A display statement can change width and crop during a showcase transition. Body text should rarely animate for atmosphere.

## Typography states

- **Rest** uses the normal role, measure, and contrast.
- **Focus** adds a persistent local cue through color, underline, ring, weight, or background.
- **Active** can change weight, grade, or fill when the selected item needs emphasis.
- **Progress** may expose a changing number, label, or tabular value. Keep the surrounding text stable.
- **Complete** can reveal the result or change the label once, then settle.
- **Warning and error** use clear labels and contrast. Do not rely on shaking or rapid color flashing.
- **Reduced motion** keeps the final typographic state immediately available.

## Variable font behavior

Variable axes are optional tools. Choose them because they solve a communication problem.

- Weight can distinguish focus or importance.
- Width can create a controlled expansion in a showcase or adapt a headline to a narrow viewport.
- Optical size can preserve detail between display and small text.
- Grade can adjust darkness without changing layout as much as weight.
- Roundedness or slant can mark a special mode when the family supports it.

Do not animate multiple axes by default. Keep the text's line breaks and reading position stable unless the user has explicitly opened a new state or the page is a showcase.

## Media and type relationship

Typography and image should share a reason for changing. A research image may reveal a caption while the title remains fixed. A product demo may expand while a short label changes to describe the current step. A decorative image may shift behind a stable statement.

When type and media compete, keep the text's meaning available first. Use the media to add context, evidence, or atmosphere after the reader can identify the statement.

## Agere decision pattern

Before proposing animated typography, state the type role, the trigger, the information gained, the anchored elements, and the static result. Then choose the smallest typographic change that communicates the state.
