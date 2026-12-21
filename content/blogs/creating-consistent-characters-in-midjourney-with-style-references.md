---
title: "Mastering Character Consistency in Midjourney with Style References"
description: "Learn how to use Midjourney's Style Reference (--sref) and Character Reference (--cref) tools to create perfectly consistent characters for your projects."
date: 2026-12-21
tags: [Midjourney, AI Art, Character Design]
---

For a long time, the "holy grail" of generative AI art was achieving perfect character consistency. Early adopters of Midjourney struggled with characters that changed facial features, hair textures, or clothing styles from one prompt to the next. While the `--seed` parameter offered a glimpse of control, it was often too rigid or too unpredictable for professional storytelling, comic book creation, or brand mascot development.

The landscape changed significantly with the introduction of Style References (`--sref`) and Character References (`--cref`). When used in tandem, these features allow creators to lock in both the aesthetic "vibe" of an image and the specific physical identity of a character. 

This guide explores how to leverage these professional-grade tools to maintain character consistency across any number of prompts, environments, and actions.

## Understanding the Difference: --sref vs. --cref

Before diving into the workflow, it is essential to distinguish between these two powerful parameters. While they look similar, they serve distinct purposes in the Midjourney ecosystem.

### Style Reference (--sref)
The `--sref` parameter is designed to mimic the aesthetic qualities of a reference image. This includes color palettes, lighting, brushstrokes, medium (e.g., oil painting vs. 3D render), and general atmosphere. It does not focus on specific objects or faces, but rather the "how" of the image.

### Character Reference (--cref)
The `--cref` parameter is the primary engine for identity. It analyzes the facial features, hair, and body type of a character in a reference image and attempts to transpose those specific traits onto your new generation. It focuses on the "who" of the image.

To achieve true consistency, you must use both. Without a style reference, your character might keep their face but shift from a cinematic photo to a watercolor painting. Without a character reference, your style might stay the same, but the person in the frame will become a stranger.

## The Foundation: Creating Your Master Character Sheet

The most effective way to start a consistent character project is by creating a high-quality "Master Image." This image serves as the source of truth for all future generations.

### Step 1: Generate the Ideal Character
Start with a descriptive prompt that defines the character's core traits. Avoid environment descriptions at this stage; keep the background neutral.

**Example Prompt:**
> A 25-year-old woman with short electric-blue pixie cut hair, wearing a high-tech tactical jacket, cinematic lighting, sharp focus, neutral grey background --ar 16:9

### Step 2: Refine and Upscale
Once you have an image that perfectly captures your character, upscale it. This high-resolution version will provide cleaner data for Midjourney’s reference algorithms.

### Step 3: Obtain the Image URL
To use an image as a reference, Midjourney needs a direct URL. If you are using Discord, right-click the image and select "Copy Link." If you are using the Midjourney website, use the "Copy Link" option from the image lightbox.

## How to Apply Character and Style References

Once you have your Master Image URL, you can begin placing that character into new scenes.

### The Basic Syntax
The syntax for using these references follows your text prompt:

`[Your New Prompt] --cref [URL] --sref [URL]`

**Practical Example:**
> The character walking through a neon-lit futuristic Tokyo street at night --cref https://image-url.com/master.jpg --sref https://image-url.com/master.jpg --ar 16:9

By using the same URL for both `--cref` and `--sref`, you ensure that the woman with the blue pixie cut (the identity) is rendered in the same cinematic style (the aesthetic) as your original master image.

## Fine-Tuning with Weights

Midjourney provides "weight" parameters that allow you to control how closely the AI adheres to the reference.

### Character Weight (--cw)
The `--cw` parameter ranges from 0 to 100.
*   **--cw 100 (Default):** Captures the character's face, hair, and clothing. This is best for maintaining a uniform look.
*   **--cw 0:** Captures *only* the face. This is the "pro secret" for changing a character's outfit or hairstyle while keeping their facial structure identical.

### Style Weight (--sw)
The `--sw` parameter ranges from 0 to 1000.
*   **--sw 100 (Default):** Provides a balanced application of the style.
*   **--sw 1000:** Heavily prioritizes the reference style, potentially overriding some of the nuances in your text prompt.
*   **--sw 50:** Softens the style influence, allowing more of the text prompt’s original aesthetic to shine through.

## Comparison: Consistency Tools in Midjourney

| Feature | Best Use Case | Control Parameter | Range |
| :--- | :--- | :--- | :--- |
| **Character Reference** | Maintaining facial features & identity | `--cw` | 0 - 100 |
| **Style Reference** | Maintaining color, lighting, & medium | `--sw` | 0 - 1000 |
| **Image Prompt** | Influencing composition and layout | `[URL] [Prompt]` | N/A |
| **Seed Number** | Replicating exact noise patterns | `--seed` | 0 - 4294967295 |

## Advanced Techniques for Professional Workflows

### 1. Mixing Multiple Style References
You are not limited to one style. You can use multiple `--sref` URLs to blend aesthetics.
`--sref URL1 URL2 --sw 200`
Midjourney will find the "average" between these two styles. This is useful for evolving a character’s world over time—for example, blending a "Cyberpunk" style with a "Noir" style for a specific chapter of a story.

### 2. Using "Style Raw" for Greater Precision
If you find that Midjourney is being too "creative" or adding unwanted artistic flourishes, add the `--style raw` parameter. This forces the engine to stick more strictly to the literal interpretation of the references and your prompt, reducing the influence of Midjourney’s internal aesthetic bias.

### 3. The "Outfit Change" Workflow
To change a character’s clothes without losing their face:
1. Use `--cref [URL]`.
2. Set `--cw 0`.
3. Explicitly describe the new clothing in your prompt (e.g., "wearing a Victorian ballgown").
4. Keep the `--sref [URL]` to ensure the lighting and skin textures remain consistent with the original.

## Troubleshooting Common Consistency Issues

### The Character Looks Like a "Twin" but Not the Same Person
This often happens when the prompt is too descriptive of physical features. If your master image is a "man with a beard," and your new prompt says "a man with a beard," Midjourney might try to generate a *new* bearded man and then blend him with the reference. 
*   **Solution:** Refer to the subject simply as "the character" or "a man" in subsequent prompts. Let the `--cref` do the heavy lifting for the details.

### The Environment is Overwhelming the Style
If the new setting (e.g., "a lush jungle") is washing out the style of your master image (e.g., "high-contrast noir"), increase your style weight.
*   **Solution:** Use `--sw 500` or higher to force the noir lighting into the jungle environment.

### Distorted Features
Sometimes, applying a character reference can lead to "over-baked" features or strange artifacts.
*   **Solution:** Lower the stylize value (`--s` or `--stylize`). If your default is `--s 250`, try dropping it to `--s 100` to allow the reference more room to render cleanly.

## Frequently Asked Questions

### Can I use --cref with real photos of myself?
Yes. You can upload a photo of yourself to a private Discord message, copy the link, and use it as a `--cref`. However, Midjourney is designed to maintain "character" rather than perform a perfect "deepfake" or face swap. It will capture your likeness, but it may stylize your features to match the artistic medium of the prompt.

### Does this work in the Niji (Anime) model?
Absolutely. The `--cref` and `--sref` parameters are highly effective in `--niji 6`. In fact, because anime styles have more defined line work and flatter colors, character consistency often works even more reliably in Niji than in the standard Midjourney model.

### How many references can I use at once?
You can use multiple URLs for both style and character. For character references, Midjourney will attempt to merge the features of the people in the images. This is a great way to create a "hybrid" character that looks like a mix of two different reference subjects.

### Can I change the character's age?
It is difficult to change age significantly using `--cref` because the parameter is designed to lock in facial structure. If you use a 20-year-old as a reference and prompt for an "80-year-old version," the results may look like a young person wearing makeup. For age progression, it is better to generate a new Master Image for that age group.

## Conclusion

The combination of `--sref` and `--cref` has transformed Midjourney from a conceptual tool into a production-ready engine for visual storytelling. By understanding how to balance identity (Character Reference) with aesthetic (Style Reference), you can move beyond one-off images and begin building cohesive worlds and recurring casts.

Start by creating your Master Character Sheet today. Experiment with the `--cw 0` setting to see how easily you can move your character through different costumes and eras, and use `--sw` to ensure every frame of your project feels like it belongs in the same universe.

**Ready to build your story?** Open Midjourney and try generating your first consistent character sequence using the techniques outlined above. The only limit is your narrative imagination.