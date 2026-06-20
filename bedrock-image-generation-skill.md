---
name: bedrock-nova-image-generation
description: Guide for generating high-quality images with Amazon Bedrock Nova Canvas. Use this skill whenever a user wants to generate, create, or produce images using the generate_image tool. Includes prerequisites, configuration, best practices for prompting, parameter optimization, batch generation, and achieving specific visual styles. Works for any image generation request paired with the Bedrock MCP server.
compatibility:
  mcp_servers:
    - amazon-bedrock
---

# Amazon Bedrock Nova Canvas Image Generation

This skill helps you create high-quality, professional images using the Amazon Bedrock Nova Canvas model (`amazon.nova-canvas-v1:0`) through the Model Context Protocol (MCP) server.

---

## Prerequisites & AWS Configuration

To successfully generate images, the Bedrock MCP server requires access to AWS. Ensure the following are set up:

1. **AWS Bedrock Access**: Enable model access to **Nova Canvas** in your AWS Console (in a supported region like `us-east-1` or `us-west-2`).
2. **AWS Credentials**: Configure your environment with credentials that have Bedrock invoke permissions using one of the following methods:
   * **Environment Variables**:
     ```bash
     AWS_ACCESS_KEY_ID="your_access_key"
     AWS_SECRET_ACCESS_KEY="your_secret_key"
     AWS_REGION="us-east-1"
     ```
   * **AWS Profile**: Set `AWS_PROFILE` in your environment to load credentials from your standard `~/.aws/credentials` file.

---

## Quick Start

The `generate_image` tool creates images from text descriptions. Basic usage:

```
I want an image of [your description here]
```

The tool will generate the image with sensible defaults: **1024x1024** resolution, **standard** quality, and **cfg_scale** of **6.5**.

---

## When to Use This Skill

Activate this skill when:
- **Generating Images from Text**: Producing visual assets from descriptions.
- **Refining Composition with Negative Prompts**: Moving objects, attributes, or styling choices out of the frame.
- **Adjusting Aspect Ratios & Sizes**: Creating banners, square icons, portrait profile shots, or high-res images.
- **Deterministic Replication**: Recreating and iteratively polishing a design using a fixed `seed`.
- **Batch Generation**: Requesting multiple image variations to evaluate different creative directions.

---

## Effective Prompting Techniques

### Anatomy of a Good Prompt
A strong image prompt includes:
- **Subject**: What you want to see (e.g., "a golden retriever")
- **Setting/Context**: Where or when (e.g., "sitting in a sunny meadow")
- **Style/Mood**: Visual tone (e.g., "soft, dreamy, painterly")
- **Details**: Specifics that matter (e.g., "blue eyes, fluffy coat")

> [!TIP]
> **Example comparison:**
> * **Weak Prompt**: "A dog"
> * **Strong Prompt**: "A golden retriever with bright blue eyes sitting in a sunny wildflower meadow, soft golden light, dreamy and gentle style"

### Negative Prompts: What to Avoid
Use **negative prompts** to exclude unwanted elements. Move all "don't want" items here rather than saying "without" or "no" in your main prompt.
* **Good approach**:
  * **Prompt**: "A peaceful beach at sunset with palm trees"
  * **Negative Prompt**: "people, crowds, boats, buildings"
* **Bad approach**:
  * **Prompt**: "A beach without people" ❌ (the model will often focus on the word "people" and add them anyway).

---

## Advanced Negative Prompting Guide

Negative prompts are one of the most powerful tools for controlling image quality. The model generates images by trying to match your positive prompt while **avoiding** elements in your negative prompt.

### 1. Quality & Technical Filters
These should go in almost every negative prompt to filter out standard AI artifacts:
```
blurry, low quality, distorted, amateur, pixelated, compressed, artifacts, noise, watermark, text, signature
```

### 2. Unwanted Objects & Elements
Specific things you don't want in the image:
```
people, faces, humans, crowds, animals, text, logos, buildings, cars, modern objects, signs
```
* **Example**:
  * **Prompt**: "An ancient temple in the jungle"
  * **Negative**: "people, tourists, modern clothing, cars, phones"

### 3. Unwanted Styles or Aesthetics
Exclude cartoonish, flat, or CGI rendering styles if you want photorealism:
```
cartoon, anime, illustration, CGI, fake, artificial, plastic, doll-like, stiff, ugly, grotesque, creepy
```

### 4. Anatomical & Technical Errors
Nova Canvas can occasionally struggle with hands, faces, and anatomy. Add these when human or animal subjects are involved:
```
deformed, mutated, extra limbs, extra fingers, wrong anatomy, distorted face, ugly face, bad hands, creepy hands, too many fingers
```

### 5. Color & Mood Control
Use negatives to prevent gloomy colors or extreme contrast:
```
dark, gloomy, desaturated, monochrome, bright neon, too colorful, dark shadows, low contrast
```

### Negation Hierarchy: What Matters Most
Exclusions at the beginning of the negative prompt carry more weight. Organize your terms from highest priority (e.g. quality filters, primary objects) to lowest priority (e.g. general styling keywords). Try to target **5-15 comma-separated terms**.

---

## Tool Parameters Explained

When calling the `generate_image` tool, configure the following parameters to adjust the output:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| **`prompt`** | `string` | **Yes** | Your detailed image description (1-1024 characters). |
| **`negativePrompt`** | `string` | No | What to exclude from the image (1-1024 characters). |
| **`width`** | `number` | No | Width in pixels. Must be **320-4096**, divisible by **16** (default: 1024). |
| **`height`** | `number` | No | Height in pixels. Must be **320-4096**, divisible by **16** (default: 1024). |
| **`quality`** | `string` | No | Choose `"standard"` (faster) or `"premium"` (higher detail, default: `"standard"`). |
| **`cfg_scale`** | `number` | No | Guidance scale. Range: **1.1 to 10** (default: 6.5). Higher forces closer prompt adherence. |
| **`seed`** | `number` | No | Seed value for deterministic output. Range: **0 to 858993459** (default: 12). |
| **`numberOfImages`** | `number` | No | Number of image variations to generate (default: 1). |

---

## Style Keywords

To control the aesthetic appearance of your images, include these key phrases in your positive prompt:

| Style | Recommended Prompt Keywords |
| :--- | :--- |
| **Photorealistic** | `photorealistic, detailed, sharp, 4K, professional photograph, studio lighting` |
| **Painterly** | `oil painting, watercolor, sketch, artistic, visible brushstrokes` |
| **Digital Art** | `digital art, illustration, concept art, stylized, vector graphics` |
| **3D / CGI** | `3D render, CGI, octane render, cinema 4D, depth of field` |
| **Cinematic** | `cinematic, Hollywood, film still, movie quality, dramatic lighting` |
| **Fantasy** | `fantasy art, epic, magical, mystical, ethereal` |
| **Retro** | `vintage, retro, 1950s style, film noir, steampunk` |

---

## Output Format

The Bedrock MCP server returns standard image content blocks. When successful, the model receives base64 encoded image data:

```json
{
  "content": [
    {
      "type": "image",
      "data": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
      "mimeType": "image/png"
    }
  ]
}
```

---

## Recipe: Getting Good Results

1. **Start Simple**: Begin with a clear, descriptive prompt without adjusting complex parameters.
2. **Refine with Negatives**: If you see unwanted elements or quality issues, add them to `negativePrompt`.
3. **Adjust CFG Scale**:
   * If the image ignores details: Increase `cfg_scale` to **7.5 - 8.5**
   * If the image looks oversaturated or burnt: Lower `cfg_scale` to **5.0 - 6.0**
4. **Batch Variations**: Request `numberOfImages: 3` to compare options side-by-side using the same configuration.
5. **Freeze & Refine**: When you get close, lock in the `seed` and modify the text prompt slightly to adjust minor elements without losing the base composition.

---

## Common Use Cases

### Portrait Photography
```json
{
  "prompt": "A woman with long red hair, ethereal beauty, soft studio lighting, portrait photography",
  "negativePrompt": "blurry, low quality, deformed, amateur, bad anatomy, text, watermark",
  "quality": "premium",
  "cfg_scale": 8.0
}
```

### Landscape Photography
```json
{
  "prompt": "A dramatic mountain range at sunrise, golden hour lighting, misty valleys, cinematic style",
  "negativePrompt": "people, crowds, buildings, vehicles, signs, low quality, blurry",
  "width": 1280,
  "height": 960
}
```

### Product Photography
```json
{
  "prompt": "A sleek wireless headphone in black and silver, professional product photography, white clean background, studio lighting",
  "negativePrompt": "people, hands, blurry, watermark, text, distorted, reflections, messy background",
  "quality": "premium",
  "cfg_scale": 8.0
}
```

---

## Troubleshooting & Error Reference

### Common AWS Error Codes
| Error Code / Message | Cause | Resolution |
| :--- | :--- | :--- |
| `ValidationException` / `Width must be divisible by 16` | The width or height requested is not a multiple of 16. | Adjust dimensions (e.g., use 1024 or 768 instead of 1000). |
| `AccessDeniedException` | AWS IAM role lacks permission for Bedrock or model invocation. | Enable model access in the AWS Console for **Nova Canvas** and verify your IAM policies. |
| `CredentialsProviderError` | AWS keys are missing, expired, or incorrect. | Verify `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are configured properly. |
| `ResourceNotFoundException` | Nova Canvas is not deployed in your target region. | Change `AWS_REGION` to a supported region (e.g. `us-east-1` or `us-west-2`). |

### Visual Issues
* **Image looks nothing like the prompt**: Increase `cfg_scale` to 7-8 and ensure you don't have conflicting terms in the positive and negative prompts.
* **Unwanted elements keep appearing**: List them explicitly at the beginning of the `negativePrompt` and make sure your positive prompt doesn't imply them.
* **Image is too blurry or low detail**: Switch `quality` to `"premium"`, add detail keywords ("sharp, detailed, 4K"), and add `"blurry, low quality, artifacts"` to your `negativePrompt`.

---

## Performance & Optimization Tips

* **Dimensions**: Larger dimensions (e.g., 2048x2048) take significantly longer to generate. Keep resolution at 1024x1024 or below during draft iterations.
* **Quality**: Premium quality takes roughly double the generation time of standard quality. Use standard quality for testing, and switch to premium for final assets.
* **numberOfImages**: Generating multiple images processes them sequentially or increases Bedrock load. Keep to 1 image for fast feedback, and 3-5 images for finalized drafts.

---

**Skill Version:** 1.1  
**Required Server:** `@zxkane/mcp-server-amazon-bedrock`
