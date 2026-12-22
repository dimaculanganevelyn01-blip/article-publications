# Building an OC-Based Chibi Sticker Pack and Animated Emotes With AI Tools

![Four chibi stickers of a purple-haired anime girl in a black outfit, showing different expressions and poses, alongside an animated version being struck by a pink heart-shaped arrow.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%202/cover%20image.gif?raw=true)

A single character illustration can become a collection of reusable chat stickers and animated GIFs. I tested a workflow using a [chibi sticker maker](https://eap.pixai.art/go/evelyn7) and Canva to turn one original character into four chibi expressions and two animated emotes.

The experiment focused on character consistency, expression extraction, background removal, and animation quality.

## The Sticker Creation Workflow

I started with an existing OC image generated using [PixAI art generator](https://pixai.art/generator/image) and Tsubaki.2. The character had braided purple hair, a flower clip, small white wings, an eye patch, and a black outfit.

![Full-body anime girl with long braided purple hair, a flower hair clip, and small white wings, wearing a black crop top, black shorts, striped thigh-high stockings, and platform boots against a plain background.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/OC%20image.png?raw=true)

I selected four expressions for the sticker pack:
- Happy
- Sleepy
- Flustered
- Surprised

## 1. Generate a Chibi Sticker Sheet

I uploaded my OC to the [PixAI Chibi Sticker Generator](https://pixai.art/ai-tools/chibi-sticker) and generated a full sticker sheet.

![Screenshots showing the PixAI Chibi Sticker Generator workflow, from selecting the generator and uploading an OC image to generating a chibi sticker sheet. ](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/pixai%20interface%201%20and%202.png?raw=true)

The initial generation cost 8,000 credits during testing. I regenerated the result at least twice to get the expressions I wanted and marked them with red boxes.

![The generated chibi sticker sheet with the chosen four expressions (happy, sleepy, flustered, and surprised) marked up with red boxes](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/main%20chibi%20sticker%20sheet.png?raw=true)

The character's hairstyle, outfit, colors, and major accessories remained consistent, although the eye patch became less visible in some expressions (happy expression).

I got my chibi character sheet with a lot of stickers, including chibi poses with different expressions, small stickers of her accessories, and matching decorations. To learn more about what the chibi sticker sheet includes, you can [read PixAI’s Chibi Sticker Generator launch post](https://blog.pixai.art/en/pixai-chibi-sticker-generator-launch/) for more details.

## 2. Extract Individual Expressions

I used PixAI Edit Pro to separate the four selected stickers.

![PixAI Edit Pro interface showing the uploaded chibi sticker sheet, the prompt for cutting our four selected expressions, and the model and 3:4 aspect ratio settings.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%202/pixai%20interface%202.png?raw=true) 

**Settings:** 3:4 aspect ratio.
**Prompt:**

Cut out the happy, flustered, surprised, and sleepy chibi expressions. Give enough space between them. Don't include the rest of the sticker and elements. Keep the happy, flustered, surprised, and sleepy chibi expressions only. Don't change poses.

![Four cut-out chibi stickers of a purple-haired anime girl showing happy, sleepy, flustered, and surprised expressions.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/initial%20sticker%20cutout.png?raw=true)

I also corrected the faded eye patch using Edit Pro, then removed the white background with [PixAI Transparent Background Generator](https://pixai.art/ai-tools/transparent-background).

![Revised initial sticker cut out checked in a checkerboard side-by-side](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Chibi%20Sticker%20Pack/revised%20and%20checkerboard%20sticker.png?raw=true)

For the final static files, I used Canva to crop each expression into a 1080 × 1080 px transparent PNG.

## 3. Create Animated GIF Emotes

With the four cropped expressions ready, I tested the [PixAI Chibi Animated Sticker Generator](https://pixai.art/ai-tools/gif-chibi-emote) using two expressions: happy and surprised.

I compared two input images for each animation: the individual cropped expression and the original OC image. This helped me check which one produced better expressions and preserved the character's appearance.

### Happy Expression: Pop Up Animation

I uploaded the cropped happy expression and original OC image in separate sessions. From the available presets (Snack Time, Cheer, Pop Up, Cheek Pinching, and Custom), I selected **Pop Up**.

![Screenshots of PixAI Chibi Animated Sticker Generator interfaces showing the uploaded happy chibi character and original character, available animation presets, and the selected Pop Up action.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Chibi%20Sticker%20Pack/pixai%20interface%20pop%20up.png?raw=true)

Generating one emote cost 18,000 credits, so testing both images required 36,000 credits.

**Results:**

![The two animated Pop Up emotes of the happy chibi character and the original OC image, running up the screen and popping up, smiling.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Chibi%20Sticker%20Pack/pop%20up%20result.gif?raw=true)

Both versions preserved my OC's eye patch, wings, and outfit. However, the cropped expression produced a stronger cheerful look, while the original image had a subtler expression and retained its pink background.

I chose the cropped version because its emotion was more noticeable and the background suited my intended chat use better.

**Downloaded file:** GIF, 960 × 960 pixels, 2.35 MB.

### Surprised Expression: Custom Animation

For the second emote, I selected the Custom option instead of using a preset. I uploaded the surprised expression and repeated the process with the original OC image.

My animation description included a heart-shaped arrow hitting the character, followed by floating hearts, a surprised reaction, and a shy blush.

Prompt:

[A tiny heart-shaped arrow suddenly flies towards the character and hits her chest gently, making her eyes widen in surprise and her mouth open in shock. Several small pink and purple hearts pop up and float around her head, bouncing playfully before fading away. She covers her mouth, then looks away, blushing shyly.]

**Results:**

![The two initial animated versions of the surprised chibi character and the original OC image, getting hit by an arrow heart, blushing.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/Chibi%20Sticker%20Pack/custom%20emote%20results.gif?raw=true)

Both versions followed the requested actions and kept the character recognizable. I liked their poses, but the original image again retained its pink background.

I selected the cropped expression because it was more suitable for the dark chat backgrounds of the platforms I use.

The Custom option also worked well for creating a specific sequence of movements. However, I noticed that the heart-shaped arrow was difficult to recognize at smaller chat sizes. Let’s try to fix it! 

Tweaked prompt: 

[A heart-shaped arrow suddenly flies in from the center of the screen, heading straight towards the character’s chest gently, making her eyes widen in surprise and her mouth open in shock. Several small pink and purple hearts pop up and float around her head, bouncing playfully before fading away. She covers her mouth, then looks away, blushing shyly.]

I uploaded the surprised expression again, then clicked **custom** and entered my updated prompt.

Here’s the result and its 128 px preview:

![Regenerated version of the custom emote surprised chibi character, with the arrow heart coming from the center of the screen, readable in chat size.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%202/updated%20custom%20at%20128px.gif?raw=true)

**Downloaded file:** GIF, 960 × 960 pixels, 2.30 MB.

**Custom Emote:** GIF, 960 × 960 pixels, 2.42 MB.

Each animated emote cost 18,000 credits at the time of testing.

## Quality Check and Results

I resized the stickers and GIFs to 128 px to check whether the expressions and movements remained readable.

| **Output** | **Result** |
| ---------- | ---------- |
| Static expressions | Recognizable at 128 px |
| Character consistency | Main outfit and features maintained |
| Transparent PNGs | No noticeable white halos |
| GIF looping | Smooth transitions |
| Pop Up animation | Clear movement |
| Custom animation | Improved arrow visibility after generation |

**Stickers:**

![The four cut-out chibi expressions viewed at chat size or 128 px.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/sticker%20128px.png?raw=true)

![The four cut-out chibi expressions viewed against a light and dark background.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/sticker%20light%20and%20dark%20bg.png?raw=true)

**Static sticker file sizes:**
- Happy: 865 KB
- Sleepy: 1.09 MB
- Flustered: 1.06 MB
- Surprised: 1.10 MB

**Emotes:**

![The two emotes of the chibi character viewed at chat size or 128 px.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%202/cropped%20128px%20emote.gif?raw=true)

![The two emotes viewed against a light and dark background.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%201/1%20and%202%20emotes%20l%20and%20d.gif?raw=true) 

**Custome emote**

![The updated custom emote viewed against a light and dark background.](https://github.com/dimaculanganevelyn01-blip/article-publications/blob/main/chibi%20sticker%202/updated%20custom%20l%20and%20d.gif?raw=true)

**Final animated GIF sizes:**
Pop Up: 2.35 MB
Custom: 2.42 MB

Both animations were exported at 960 × 960 px. I also tested the updated custom GIF in TikTok messages, where it was accepted as a sticker.

### Tools Used

| **Tool** | **Purpose** |
| -------- | ----------- |
| PixAI Chibi Sticker Generator | Create the initial expression sheet |
| PixAI Edit Pro| Separate expressions and correct details |
| PixAI Transparent Background Generator | Remove background |
| Canva | Crop individual square stickers |
| PixAI Chibi Animated Sticker Generator | Generate animated emotes |

## Conclusion

This workflow made it possible to create four static stickers and two animated emotes from one OC image. The most important steps were selecting recognizable expressions, checking character details after generation, and previewing the final files at a smaller size.

For anyone building an OC-based sticker pack, starting with a single character reference and expanding it into individual expressions can be a practical approach. Try exploring with your OC using the [PixAI Chibi Sticker Generator](https://pixai.art/ai-tools/chibi-sticker) and use the [Chibi Animated Sticker Generator](https://pixai.art/ai-tools/gif-chibi-emote) for the animated versions! 
