# Prompt structure to preserve

Use this skeleton for every default horizontal prompt. Square brackets are authoring slots; resolve all of them before delivering. Do not copy the sample discovery scene into a different game. Use natural, specific sentences rather than a pile of quality adjectives.

```text
Create a world-class, highly clickable YouTube gaming thumbnail for a [game and mode] video titled “[video title].” The title is context only; render only the separately specified headline.

OUTPUT:
16:9 landscape, 1280x720 composition, premium professional gaming-thumbnail quality.

CORE CONCEPT:
[A single visually legible situation grounded in the actual video. State what the viewer immediately understands, what remains unresolved, and why the contrast matters. Distinguish visual dramatization from factual evidence when relevant.]

COMPOSITION:
LEFT THIRD: [Specific subject or space, approximate scale, silhouette, materials, lighting, and its relationship to the central story. Reserve clean text space if appropriate.]

CENTER: [The decisive relationship, action, obstacle, or purposeful negative space. Describe sightlines and what must remain legible.]

RIGHT THIRD: [Complementary subject or space. State body language, orientation, scale, and separation if a character exists. Do not automatically add a face.]

TEXT — MUST BE INCLUDED DIRECTLY IN THE IMAGE:
Render the exact headline:

“[Exact headline with intended line breaks]”

[Precise placement, font character, letter scale, color, outline/shadow only as useful, and readability priority. Specify that the title is not additional on-image text.]

VISUAL STYLE:
[Target game's distinctive proportions, shape language, rendering/materials, environment, controlled palette, key/fill/rim lighting, depth, and compositing. Name the focal order and eye path. Retain game recognition.]

THUMBNAIL DESIGN RULES:
The story should be graspable at a glance. [Specific hierarchy, silhouette, and small-screen simplification rules.] Minimal clutter. No tiny unreadable details. No random arrows, unnecessary circles, fake YouTube interface, watermarks, logos, extra text, or additional captions. [Specific artifacts, fabricated evidence, or cross-game elements to exclude.]

TEXT ACCURACY IS CRITICAL:
The only text in the final image must be exactly “[Exact headline as a continuous phrase]” with the spelling, capitalization, punctuation, and line breaks specified above. Do not add any other writing.

FINAL GOAL:
[A precise creative payoff: what question this image raises, what should feel distinctive, and how it fits the actual video's promise. Premium intentional gaming-thumbnail art direction.]
```

## Text-free request

Preserve both text-related section labels. Under the first, write `None. Render no text.` Under the accuracy section, write `The final image must contain no text, letters, numbers, logos, or watermarks.` Do not leave a headline slot blank or ask for unreadable decorative interface text.

## Composition flexibility

The section labels are a planning grid, not panel borders. A car, structure, weapon, or player may occupy most of the image. Use the other zones for an obstacle, context, or negative space. For a diagonal scene, describe how it crosses the zones. For a comparison scene, state which visual variable changes and which stays constant. Do not force a left scene, center doorway, and right shocked player into every output.

## Prompt compression

Preserve every required section, but remove redundant adjectives and conflicting render requests. A single consistent physical relationship is more useful than repeated “epic,” “insane,” or “ultra realistic.” Prioritize game fidelity, focal scale, evidence, and exact text. When a model cannot render text reliably, keep the art brief intact and propose a separate text pass after inspecting the result.
