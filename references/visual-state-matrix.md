# AgereBlossom visual-state matrix

Use this reference when a surface has several component, system, or content states. The matrix keeps a vivid interface understandable under pressure.

## State construction

For every state, write five values.

1. **Meaning** explains what changed for the user.
2. **Trigger** names the input, event, or system condition.
3. **Primary signal** identifies the one strongest visual change.
4. **Supporting signal** adds a label, icon, shape, border, or motion cue.
5. **Settle** describes the stable result after the feedback ends.

Example

```text
Meaning: the export is ready
Trigger: the server completed the export
Primary signal: the progress field becomes a solid active field
Supporting signal: “Download ready” with a check icon
Settle: the download action remains visible and the animation stops
```

## State families

### Interaction states

Rest, ready, hover, preview, focus, press, and commit describe the user's relationship to a control. Keep the control's size and position stable. Change its local treatment and confirm the resulting action.

### System states

Loading, progress, success, warning, error, and unavailable describe work or constraints outside the user's immediate pointer movement. Give these states text or a persistent symbol. A spinner alone does not explain what is happening.

### Content states

Empty, populated, filtered, selected, expanded, collapsed, and updated describe the content itself. Keep the user's location clear. If the content changes size, anchor the change to the control that caused it.

### Page states

Resting, announcement, active, transition, completion, and recovery describe the composition as a whole. Page states should change one dominant field while preserving the main navigation, headline relationship, and primary action.

## Priority rules

When states overlap, apply the strongest user need first.

1. Safety, error, or recovery information
2. Keyboard focus and current input target
3. Loading or progress information
4. Success or completion confirmation
5. Hover, preview, and ambient expression

An expressive gradient can remain in the background while an error state is active, but it must not reduce the message's contrast or compete with the recovery action.

## Motion rules

- Use one main movement and one supporting treatment for a state change.
- Use immediate response for press and focus.
- Use measured motion for progress when real progress is available.
- Use one arrival transition for success, completion, or a newly revealed section.
- Keep error feedback calm and local. A repeated shake becomes noise and can be harmful for some users.
- Stop ambient motion when the user needs to read, compare, correct, or recover.

## Reduced-motion result

Every state must have a direct static version. Replace movement with a persistent fill, border, icon, label, position, or shape change. The user should receive the same meaning and the same next action.

## Review questions

- Can the user name the current state from the interface?
- Does the state have a stable result?
- Is the strongest signal attached to the correct element?
- Does focus remain visible?
- Does the state preserve the user's reading or working position?
- Does the reduced-motion version carry the same information?
