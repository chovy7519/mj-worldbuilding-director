# Midjourney 8.2 Prompting

This reference converts a completed Visual Direction into a production prompt. It does not replace the worldbuilding work.

## Prompt Contract

Order information by image impact:

```text
subject
→ defining spatial relationship
→ distinctive visual DNA
→ shot and camera
→ realism and material
→ atmosphere
→ quality / production design
→ three to six negatives
→ parameters
```

Default length is **120–220 English words**. This is a compression target, not a reason to omit a fact that changes the image. Apply the deletion test: if removing a phrase would not change subject, spatial reading, camera, material, atmosphere, or drift control, remove it.

Prefer concrete controls over praise:

```text
camera 80 meters underwater looking upward
```

has more control value than:

```text
epic, stunning, breathtaking, incredible masterpiece
```

Use one clean English prompt. Keep analysis outside it unless the user requests `/prompt-only`.

## Compression Layers

### CORE

Keep the thesis, primary subject, defining spatial relationship, two to four Visual DNA motifs, and the hero shot.

### CONTROL

Keep only the material, scale cue, realism, lighting, atmosphere, and composition details that prevent a likely failure.

### AVOID

Keep three to six negatives aimed at the actual misread. A short precise blacklist is stronger than a catalogue of everything unwanted.

## Parameters as Strategy

Use `--v 8.2 --style raw` by default. Choose the remaining parameters from the task:

| Goal | Typical choice |
|---|---|
| cinematic hero or establishing shot | `--ar 16:9` |
| broad city/world overview | `--ar 21:9` |
| vertical infrastructure or shaft | `--ar 2:3` |
| design verification | lower `--s`, lower `--chaos` |
| visual exploration | moderately higher `--chaos` |

Do not mechanically fix `--s` or `--chaos`. Use them to match whether the user is validating a design or exploring alternatives. Explain a parameter change only when not using `/prompt-only`.

## Command Transformations

- `/short`: remove secondary lore, repeated materials, generic quality words, and nonessential negatives. Keep the thesis, spatial relation, camera, and strongest drift control.
- `/expand`: add a missing causal, spatial, material, scale, or camera control. Never paste the whole internal analysis into the prompt.
- `/variations`: write three prompts or direction blocks that share the same Concept Thesis and locked rules but vary one major choice—camera, spatial emphasis, or material expression.
- `/shot <description>`: hold world rules and Visual DNA constant. Replace hero shot, camera, composition, depth hierarchy, atmosphere, and aspect ratio only where needed.
- `/prompt-only`: emit the prompt alone, including parameters.

## Drift Diagnosis Before Rewrite

`/refine` must follow this sequence:

```text
user feedback / generated result
→ name the visible drift
→ identify likely trigger phrases or missing priorities
→ choose a targeted correction
→ rewrite only necessary prompt parts
→ verify locked rules and new drift risks
```

Example:

```text
FEEDBACK: too much like an oil rig
LIKELY TRIGGERS: offshore engineering, steel megaframe, maintenance dock, caisson
CORRECTION: reduce industrial vocabulary; increase inhabited urban density and civic space; preserve floating logic and structural credibility
REWRITE: change only the subject hierarchy, structural description, and negatives
```

Do not restart from a blank prompt unless the user invokes `/reset` or the Concept Thesis itself changed. The point of refinement is controlled correction, not stylistic amnesia.

## Failure Controls

Before delivery, ask what the prompt is most likely to become:

- oil rig or offshore platform;
- artificial island;
- luxury resort;
- single circular megastructure;
- generic white sci-fi architecture;
- fantasy Atlantis or underwater palace;
- industrial machine with no inhabited city.

Choose only the negatives relevant to the brief. Pair each major negative with a positive priority: “not oil rig” is weaker than “inhabited metropolitan districts, civic spaces, public water transit.”

## Minimal Production Skeleton

```text
[subject and world cause], [defining spatial relationship], [two to four visual DNA motifs], [hero shot and camera], [material and scale cue], [atmosphere], [grounded production design], not [three to six likely misreads] --ar [ratio] --v 8.2 --style raw --s [value] --chaos [value]
```

Fill the skeleton only after the Visual Direction is closed. Never use it as a substitute for deciding what the world means.
