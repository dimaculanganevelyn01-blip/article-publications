# Testing Tsubaki 3.5 Model Focus: Default vs. Male vs. Female

![PixAI Tsubaki 3.5 Default, Male, and Female mode results comparison](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Default,%20Male%20or%20Female/Cover%20Image%202.png?raw=true)

[Tsubaki 3.5](https://eap.pixai.art/go/evelyn8) offers three Model Focus options: Default, Male, and Female. I tested these settings using the same prompts across three anime illustration scenes to see how they affect character appearance, outfit accuracy, and scene consistency.

## Key Findings

| **Mode** | **Observations** |
| -------- | ---------------- |
| Default | Good general results with subtler masculine and feminine features. |
| Male | Stronger masculine proportions; worked well for two-character and single character illustrations. |
| Female | More pronounced feminine features and better results for the single female character. |

## Testing Setup

I generated seven images across three scenes using the following rules:
- Same prompt for each mode within a scene
- Consistent aspect ratio and XL resolution
- Same seed for the first scene
- One image per mode per scene

**Test Date:** December 23, 2026

Model Focus was tested through text-based generation. Image references were not supported with this setting during testing

What I checked for each test:
- Character reads clearly as described in the prompt (age, face, build, hair)
- Outfit details from the prompt are there
- The background described is present

## Test Results

### 1. Single Male Character

Generation Settings: 

Aspect Ratio: 3:4 portrait

Resolution: XL

Seed: 5187731445702957 

Shared prompt:

[Anime-style full-body illustration of a tall semi-muscular, stylish man with curtain black hair, loose strands framing his face, round black glasses, and a black fitted head covering with large grey earmuffs. He wears a black sleeveless top, a loosely draped grey plaid shirt over his shoulders with the sleeves hanging down, baggy blue-grey cargo pants, a black belt, silver waist chains, a wristwatch, and chunky dark boots. He is captured in a dynamic stepping pose, leaning forward while looking back over his shoulder, one hand holding the strap of his backpack. He is just stepping out of his bedroom through an open doorway. Behind him is a cosy, slightly messy bedroom with burgundy walls, music posters, a clothing rack, scattered books, headphones, and minimalist dark furniture, reflecting his laid-back streetwear aesthetic. Soft natural indoor lighting, muted grey tones, detailed anime illustration, elegant linework, full-body composition.]

![Two generated anime illustrations comparing the Default and Male modes, showing a semi-muscular male character stepping out of his bedroom with the requested outfit and background details.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Default,%20Male%20or%20Female/Test%201%20Updated.png?raw=true)

Both modes captured the character, outfit, and background well, but neither followed the instruction to look back over his shoulder.

The Default result had a slimmer, slightly shorter silhouette with some muscle definition. The Male result showed broader shoulders, more defined arms, and a more athletic build. Its lighting also stood out, making it my preferred choice for this male OC.

### 2. Single Female Character

Generation Settings:

Aspect Ratio: 3:4 portrait

Resolution: XL

Seed: Not set

Shared prompt:

[Full-body anime illustration of a young woman standing inside a simple roadside waiting shed, holding a bouquet of flowers wrapped in brown paper. Warm golden-brown hair in a loose half-up hairstyle with a small hair clip and face-framing strands. Wearing a dusty rose sleeveless top with a large dark red rose brooch, light sage-green cropped cardigan with long sleeves, and a flowing pale pink maxi skirt. One hand holds the bouquet close to her chest while the other rests naturally at her side. Gentle expression and relaxed standing pose. Simple concrete waiting shed with a basic roof, open sides, and a wooden bench, no trees or elaborate surroundings. Late afternoon sunlight, warm golden-orange lighting, dramatic anime-style shading, rich natural colours, detailed anime background.]

![Two anime illustrations comparing the Default and Female modes, featuring a young woman holding a bouquet inside a roadside waiting shed.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Default,%20Male%20or%20Female/Test%202%20Updated.png?raw=true)

Both modes captured most of the prompt, but missed a few details. Default failed to produce the requested full-body framing, while both results obscured the sleeveless top with the cardigan. They also included trees and a bus stop sign despite the instruction to keep the surroundings simple.

Female mode got the full-body framing right and gave the character a more defined feminine silhouette. Both results had good lighting and art styles, but Female is my pick for this scene.

### 3. Male and Female Characters

Generation Settings: 

Aspect Ratio: 4:3 landscape

Resolution: XL

Seed: Not set

Shared prompt:

[Two-character anime summer camping scene, medium full shot showing both characters from the waist up. A young woman with light olive-green hair in a loose low ponytail, wearing a fitted white sleeveless top, holds a canned drink in one hand while feeding the boy a piece of grilled barbecue using a skewer. Beside her, a tall young man with messy reddish-brown hair wears a white T-shirt and beige apron with a black paw-print design and dark shoulder straps. He leans toward her to take a bite while holding barbecue tongs and tending the grill. A round portable charcoal grill filled with grilled meat, corn, tomatoes, mushrooms and vegetables is visible in the foreground, with plates of food nearby. Both characters are close together, sharing a playful and affectionate moment. Inside a simple camping tent, bright summer afternoon sunlight, warm natural lighting, vibrant anime colours, expressive faces, cinematic hand-drawn anime aesthetic. Keep the two characters and their feeding interaction as the main focus.]

![Three generated anime illustrations comparing Default, Male, and Female modes, featuring a couple sharing grilled barbecue inside a summer camping tent.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Default,%20Male%20or%20Female/Test%203%20Updated.png?raw=true)

All three modes handled the characters, outfits, and scene well, with the background staying consistent. The main differences were in the character designs and how each mode interpreted their features.

Default followed most instructions, though the male character's hair came out longer than requested. Male mode gave him a more masculine appearance without changing the female character's look. Female mode kept her feminine features but missed the instruction to have her hold the canned drink. It also left the male character's appearance unchanged.

I'd choose the Male result for this scene because it followed the prompt well and kept the overall composition looking natural.

## Recommended Mode by Scene

| **Scene** | **Recommended Mode** |
| --------- | -------------------- |
| Single male character | Male |
| Single female character | Female |
| Two-character scene | Male |

## Limitations
- Results may vary depending on the prompt.
- Model Focus did not support image references during testing.
- Some outfit and framing instructions were missed even when using the preferred mode.

## Conclusion
[Tsubaki 3.5](https://eap.pixai.art/go/evelyn8)'s Model Focus can influence character appearance without requiring a completely different prompt. Male mode worked best for my male OC and couple scene, while Female mode produced my preferred single female character result.

Default remains a useful option for the general generation when stronger gender-specific features aren't necessary.
