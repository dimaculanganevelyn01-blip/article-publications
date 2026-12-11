# Preparing an AI VTuber Character for a Live2D Artist Handoff

![Three panels showing a VTuber character concept, annotated character reference sheet, and Live2D movement breakdown.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/cover%20image.png?raw=true)

An AI-generated VTuber concept can help establish a character's appearance, but a single image is not enough for a complete Live2D commission. Artists may still need details that aren't visible in the original design, such as the back of the hair, covered accessories, and parts intended for animation.

This guide documents my workflow for turning an AI-generated character concept into a more complete Live2D handoff package. I used [PixAI OC Maker](https://eap.pixai.art/go/evelyn5) to create my character, Yosu, then prepared additional references, movement notes, and a checklist for the artist and rigger.

## Workflow Overview
1. Define the purpose of the character concept.
2. Generate and select a full-body design.
3. I0dentify hidden or unclear character details.
4. List the parts that may need separate movement.
5. Organize the reference into a handoff package. 

## 1. Define the Purpose of the Concept

Before generating the character, decide how the image will be used.

Possible purposes include:
- Establishing the final character design before commissioning a model.
- Providing the main visual reference for a Live2D artist.
- Sharing the character concept with a friend or team.
For this test, I wanted a full-body concept that could serve as the main reference for a Live2D artist.

## Generate the Character Concept

I used [PixAI OC Maker](https://eap.pixai.art/go/evelyn5) to generate a full-body character design. The tool allows users to describe a character and select an aspect ratio. Once I clicked Continue to generator, my character description was already filled-in with my chosen aspect ratio and Tsubaki.3 Flash model selected. I also optionally use an [MM_LORA](https://pixai.art/model/2084564776110380113/2084564777091847262) to guide the result.

![PixAI OC Maker interface step-by-step screenshot](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/joint%20interface.png?raw=true) 

### Character Specifications

| **Detail** | **Description** |
| ---------- | --------------- |
| Character | Yosu|
| Concept | Laid-back, rebellious biker |
| Test Date | December 8, 2026 |
| Aspect ratio | 3:5 portrait |
| Model | Tsubaki.3 Flash |
| Batch | 4 Images |
| Optional community LoRA | [MM_LORA](https://pixai.art/model/2084564776110380113/2084564777091847262) |

**Prompt**

[A full-body tall muscular anime male character standing upright in a relaxed, confident front-facing pose, facing directly toward the viewer. He has slightly messy, voluminous dark navy-black hair with textured layers and loose strands framing his face. He wears a distinctive black leather newsboy cap with a rounded, slightly oversized crown, a short curved front brim, glossy distressed leather texture, visible panel stitching, and subtle metallic details. The cap sits naturally and slightly low on his forehead, creating a cool vintage street-fashion appearance. He wears small heart-shaped sunglasses with dark purple-pink tinted lenses and thin stylish metallic frames. The glasses are fully worn and properly positioned over both eyes. His outfit consists of a slightly oversized, glossy black leather biker jacket with wide lapels, silver zippers, metallic snaps, detailed stitching, and natural leather folds. Underneath, he wears a loose, simple white shirt. Pair it with relaxed, slightly baggy blue-grey denim trousers with natural creases and a comfortable fit. Add a black leather belt with a prominent silver buckle, subtle hanging accessories, and sleek black leather boots. Modern anime character illustration, expressive hand-drawn linework, rich painterly shading, detailed glossy leather textures, carefully rendered denim folds, natural anatomy, sophisticated lighting, clean light neutral background.]

I generated four images and selected the first result. It showed more of his eyes and had a more natural stance.

![PixAI art generated four character concept images with the first result highlighted with a red box. ](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/four%20images%20Yosu.png?raw=true)

However, some details were still unclear:
- The sunglasses and cap covered parts of his face.
- His exact eye color wasn't easy to identify.
- Neither hand was fully visible.

**Observation**: A full-body concept is useful for establishing the overall appearance, but it may not show every detail an artist needs.

## 3. Identify Hidden Character Details

I reviewed the selected image and listed the features that were hidden or unclear. Instead of leaving these details open to interpretation, I prepared additional close-up references.

![Annotated character close-ups highlighting the hidden hair, ears, eyes, and the character’s left hand.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/close%20up%20mark%20ups.png?raw=true)

**Yosu's hidden details**

| **Area** | **What was unclear** | **What I added** |
| -------- | -------------------- | ---------------- |
| Hair | Hair underneath and behind the cap | Front, side, and back hair views without the hat |
| Ears | Right ear hidden; left ear partly visible | Small silver hoop earring stack on the right ear |
| Eyes and eyebrows | Eye color unclear; eyebrows partly covered | Brown eyes (#67461e) and thick, slightly arched eyebrows |
| Hands | Left hand hidden in pocket | Silver rings on the left ring finger and thumb |

I generated these detailed drafts using PixAI Edit Pro, with the original concept image as a reference. I labeled them **“AI draft, for reference only”** so they wouldn't be mistaken for finalized artwork.

![AI-generated character detail reference sheet showing eye close-ups, front, side and back hair views, ear piercings, hand details, and silver rings.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/AI%20generated%20added%20views.png?raw=true)

The generated details were generally consistent with Yosu's original design. One difference I noticed was that the generated body parts had slightly darker skin shading, so I added a note for the artist.

I then extended the reference sheet in Canva, numbered each element, and placed the close-ups beside their corresponding notes.

![Annotated VTuber character sheet showing the close-ups of the hidden hair, eyes, ears, and left hand, numbered with notes.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/Marked-up%20version.png?raw=true)

For tips about turnarounds and expressions, you can visit [PixAI’s OC & VTuber character sheet guide](https://blog.pixai.art/en/oc-vtuber-character-sheet-generation-guide-building-a-consistent-ai-character-with-pixai/).

## 4. List the Parts That May Need Separate Movement

A Live2D model uses separate artwork layers for animation. You don't need to decide the final layer structure yourself, but you can identify which character parts you want to move independently.

Here is the movement list I prepared for Yosu:

| **Part** | **Intended movement** |
| -------- | --------------------- |
| Front, side, and back hair | Bangs movement, individual side hair movement, hair sway |
| Hat | Slight independent movement |
| Eyebrows (L/R) | Face expressions |
| Eyes (L/R) | Blinking and eye movement |
| Mouth | Talking and mouth expressions |
| Head | Head tilting |
| Neck | Head and body movement |
| Body | Upper body movement |
| Glasses | Subtle movement with the head |
| Earrings | Independent swinging movement |
| Arms (L/R) | Arm Movement |
| Jacket body | Subtle sway | 

I also created a separate annotated sheet to show the parts and their intended movements.

![Annotated VTuber character body part movement for Live2D Modeling, with notes and specific movement instructions.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/Movement%20Annotation.png?raw=true)

The artist will decide the final layer separation and PSD structure. The rigger will determine how 
the parts move, including physics and expressions. My role is to communicate which details and movements matter to the character. 


## 5. Organize the Live2D Handoff Package

Once the concept and reference sheets are ready, organize the files into one folder with clear filenames.

For Yosu, the handoff package includes:
- Final full-resolution concept image
- Marked-up character sheet showing hidden details
- Color list with hex codes
- Live2D parts movement annotation
- Live2D handoff checklist
- Additional AI-generated detail drafts for reference

**Yosu's color specifications**

| **Feature** | **Hex code** |
| ----------- | ------------ |
| Hair | #4e597 |
| Eyes | #67461e |
| Skin | #e8cbba |
| Main outfit | #121214 |
| Accent | #4f6472 | 

![Screenshot showing Yosu’s Live2D handoff files, with the final concept image, color hex codes, Live2D body parts movement, concept mark down, AI-drafts, and Live2D handoff checklist.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/VTuber%20Avatar%20Concept/files%20screenshot.png?raw=true)

## Concept-Only vs. Full Handoff Package

A concept image may be enough for an early discussion or a rough commission quote. A more complete package is useful when you're ready to commission the model.

|   | **Concept Only** | **Full handoff package** |
| - | ---------------- | -------------------------|
| What you send | Full-body character overview | Concept, marked-up references, movement sheet, color swatches, and checklist |
| What the artist can see | Overall character appearance | Overall design and additional details that aren't visible in the concept |
| Possible follow-up | Artist may need to ask about hidden features and missing views | Artist may still need to clarify unclear or inconsistent references |
| Best use for | Early discussions and rough quotes | Early discussions and rough quotes |

AI-generated detail drafts are references, not finalized artwork. They may contain inconsistencies, so the artist should confirm any unclear details before creating the layered model.

## Copyable Live2D Handoff Checklist

Use this template to organize your own character details before sending the files to an artist.

Character name: _________________

Concept image: [file name], AI concept, final design

Colors (hex): hair ___ / eyes ____ / skin ____ / main outfit _____ / accent ____

Left/right details: _____________________________

Hidden areas and my decisions:
1. 
2. 

Parts I want to move separately: _________________

Extra reference images (AI drafts): _______________

Always: ______________________

Never: ______________________

Decided by the artist: layer split, PSD structure

Decided by the rigger: movement, physics, expressions

Next step and who does it: _______________________

**Yosu’s completed checklist**

Character name: Yosu
Concept image: Final concept image, AI concept, final design
Colors (hex): hair #4e5971 / eyes #67461e / skin #e8cbba / main outfit  #121214 / accent #4f6472
Left/right details: silver ring stack on his left hand, on the thumb and the ring finger. 

Hidden areas and my decisions:

1. Hair: Front, side, and back view of his hair without the hat (AI draft, for reference only).
2. Ear and earrings: Silver earring stacks on his right ear only, tiny hoops. (AI draft, for reference only). 
3. Eyes and eyebrows: Eye color is #67461e. Eyebrows are thick and slightly arched. (AI draft, for reference only).
4. Arms, hands, and sleeves: Silver ring stack on his left hand, one on the ring finger and one on his thumb (AI draft, for reference only).

Parts I want to move separately: Front, side, and back hair, hat, eyebrows (L/R), eyes (L/R), mouth, head, neck, body, glasses, earrings, arms (L/R), jacket body
Extra reference images (AI drafts): AI-drafts, close-up features reference
Always: maintain Yosu’s signature biker aesthetic and recognizable features.
Never: alter his signature accessories, hairstyle, or overall dark streetwear style.
Decided by the artist: layer split, PSD structure
Decided by the rigger: movement, physics, expressions
Next step and who does it: Layered artwork from the artist and animation with Live2D rigger.

## Frequently Asked Questions

### Can AI make a VTuber model?
AI can help create the initial character concept, but a fully rig-ready VTuber model still requires layered artwork and rigging by the appropriate artist and rigger.

### Can I use an AI image as a Live2D commission reference?
Yes. However, a single front-facing image may hide the side or back of the character's design and other covered details. Prepare an annotated reference sheet to clarify the approved design.

### What should I send to a Live2D artist?
Prepare the final concept image, color swatches with hex codes, marked-up references, a movement annotation sheet, and a handoff checklist. Additional AI-generated details can also be included as references, with clear labels.

## Conclusion

An AI-generated image can help establish a VTuber character's appearance, but it is only the starting point. Preparing additional views, identifying hidden details, listing intended movements, and organizing the references can make the handoff clearer for both the Live2D artist and rigger.

For this test, I used [PixAI OC Maker](https://eap.pixai.art/go/evelyn5) to establish Yosu's concept, then used additional reference drafts and annotations to prepare the handoff materials. The final layered artwork and rigging still need to be handled by the artist and rigger.

