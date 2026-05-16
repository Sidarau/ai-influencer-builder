# AI Character Creation and Consistency

## Table of Contents
1. [Character Design Principles](#character-design-principles)
2. [Visual Consistency Techniques](#visual-consistency-techniques)
3. [Tool-Specific Workflows](#tool-specific-workflows)
4. [Character Prompt Engineering](#character-prompt-engineering)
5. [Content Generation at Scale](#content-generation-at-scale)

---

## Character Design Principles

### The Consistency Problem
The #1 reason AI influencers fail is inconsistent character appearance. If your character's face changes between posts, audiences cannot build recognition or trust. Consistency requires engineering, not just good prompting.

### Character Foundation Checklist
Before generating any content, lock in these elements:

**Physical Identity**
- [ ] Unique name (avoid common names - use generated names like "Lyra Koss" or "Mira Vance")
- [ ] Exact age
- [ ] Ethnicity/mix (be specific: "Korean-Scandinavian mix")
- [ ] Distinguishing features (freckles, scar, beauty mark, heterochromia, tattoo)
- [ ] Hair (exact color, length, style - e.g., "shoulder-length platinum blonde with dark roots")
- [ ] Eye color (specific: "hazel with gold flecks")
- [ ] Body type (athletic, slim, curvy - match to niche)

**Personality & Backstory**
- [ ] 3-5 core personality traits
- [ ] Background story (where "from," what "does")
- [ ] Speech style (professional, casual, motivational, sarcastic)
- [ ] Content tone (educational, inspirational, entertaining)

**Visual Style**
- [ ] Signature color palette (1-2 primary colors)
- [ ] Typical wardrobe style (athleisure, business casual, streetwear)
- [ ] Preferred settings (gym, office, coffee shops, nature)
- [ ] Photo aesthetic (bright and airy, moody, neon, natural)

### Three AI Influencer Archetypes

**Type 1: The Fitness/Lifestyle Model**
- Purpose: Brand deals, fitness programs, supplement partnerships
- Style: Photorealistic, aspirational
- Content: Gym workouts, healthy meals, lifestyle shots
- Example: Aitana Lopez (380K followers, $11K/month)

**Type 2: The Digital Course Seller/Expert**
- Purpose: Sell digital products, courses, templates
- Style: Professional but approachable
- Content: Tips, tutorials, "how I" stories, educational carousels
- Example: Faceless finance accounts with AI spokesperson

**Type 3: The AI Clone**
- Purpose: Scale your existing personal brand without filming
- Style: Matches your real appearance
- Content: Same topics you already cover, but AI-generated
- Note: Requires 12-20 reference photos for training

---

## Visual Consistency Techniques

### Technique 1: Character Reference Sheets (CRS)
Create a master document containing:
1. 4-6 approved headshots showing different angles
2. Full-body shots in signature outfits
3. Close-ups of distinguishing features
4. Color palette swatches

Use this CRS as an image prompt reference for EVERY generation.

### Technique 2: Seed Locking
All major AI tools support seed values:
- **Purpose**: Seeds control the random initialization. Same seed + same prompt = similar output.
- **Workflow**: Find a seed that produces a good result, then reuse it with pose/scene variations.
- **Limitation**: Seeds alone won't maintain consistency across different prompts.

### Technique 3: LoRA Training (For Advanced Users)
LoRA (Low-Rank Adaptation) fine-tunes a model on your character:
- **Requirements**: 15-20 high-quality character images with varied poses but consistent features
- **Result**: 95%+ consistency across generations
- **Tools**: FluxTrain, Kohya_ss, or platform-built trainers (Ryla.ai, The Influencer AI)
- **Time**: 25-30 minutes training, then instant generation

**LoRA Best Practices**:
- Training images should include: different outfits, expressions, lighting conditions, backgrounds
- Tag each image with your character's unique name (e.g., "XUOSOS-person")
- Use regularization images to prevent overfitting
- Keep denoising strength between 0.3-0.5 for pose changes

### Technique 4: Image-to-Image (Img2Img) with Reference
Use an existing approved image as structural guidance:
- **Denoising strength**: 0.3-0.5 to change pose/outfit while keeping identity
- **ControlNet**: Add pose or depth maps to control body position
- **Reference mode**: Some tools let you paste a reference face that gets applied

### Technique 5: Dedicated AI Influencer Platforms
Platforms with built-in consistency (no technical setup):
- **Ryla.ai**: Persistent AI identity across images and videos, all-in-one system
- **The Influencer AI**: Batch generation (12+ images per click), video with lip-sync
- **Overchat AI**: Free tier, unlimited influencers, builder with infinite variations
- **Higgsfield**: Viral content focus, built-in monetization tools

---

## Tool-Specific Workflows

### Midjourney Workflow (Highest Image Quality, Lower Consistency)

**Step 1: Generate Base Character**
```
/imagine prompt: photorealistic portrait of [CHARACTER DESCRIPTION], studio lighting, 85mm lens, sharp focus on face, high detail skin texture --ar 1:1 --style raw --s 250
```

**Step 2: Create Variations with Character Reference**
```
/imagine prompt: [CHARACTER NAME] wearing [OUTFIT], at [LOCATION], [ACTION], photorealistic, 85mm lens --cref [URL_OF_BASE_IMAGE] --cw 100 --ar 9:16
```

**Key Parameters**:
- `--cref [URL]`: Character reference (Midjourney v6+)
- `--cw 0-100`: Character weight (100 = full face+body+clothes, 0 = just face)
- `--sref [URL]`: Style reference for consistent aesthetics
- `--seed [NUMBER]`: Lock randomness

**Consistency Tips for Midjourney**:
- Always use `--style raw` for photorealistic results
- Include character name as a token in every prompt (treat it like a trigger word)
- Create a private Discord server to store and organize approved reference images
- Use the Vary (Region) feature to fix specific areas without regenerating everything

### Stable Diffusion/FLUX Workflow (Best Consistency, Requires Setup)

**Step 1: Generate Training Images**
Generate 15-20 base images with your character:
- Vary: outfits, expressions, backgrounds, lighting
- Keep consistent: face structure, hair, distinguishing features

**Step 2: Train LoRA**
Use Kohya_ss or FluxTrain:
- Learning rate: 1e-4 for FLUX, 5e-4 for SDXL
- Steps: 1000-2000
- Save every N steps, test intermediate models

**Step 3: Generate with LoRA**
```
<lora:CHARACTER_NAME:0.8> portrait of CHARACTER_NAME at the gym, wearing Nike sports bra, sweat glistening, dramatic lighting, photorealistic, 8k, highly detailed
```

**LoRA Prompting Tips**:
- Always include the LoRA tag AND character name
- Weight 0.7-0.9 for good balance of consistency and variety
- Use negative prompts to prevent common drift issues
- Enable ADetailer to auto-fix faces in wide shots

### DALL-E 3 Workflow (Simplest, Good for Beginners)

**Step 1: Create Character Sheet**
```
Generate a character reference sheet for [NAME], a [AGE]-year-old [ETHNICITY] woman. Include: front-facing portrait, side profile, 3/4 view, smiling expression, serious expression. She has [DISTINGUISHING FEATURES]. Photorealistic style.
```

**Step 2: Generate Scenes**
```
Using the character from the reference image, show her [ACTION] at [LOCATION] wearing [OUTFIT]. Maintain exact same face, hair, and features. Photorealistic, Instagram aesthetic.
```

**Key**: Always reference the previous approved image in your prompt.

---

## Character Prompt Engineering

### The Anatomy of a Character Prompt

Structure: `[SUBJECT] + [CLOTHING] + [LOCATION] + [ACTION] + [CAMERA] + [STYLE] + [LIGHTING]`

**Example - Fitness Influencer**:
```
Subject: Lyra Voss, 25-year-old athletic woman, defined jawline, freckles across nose, heterochromatic eyes (left blue, right green), platinum blonde ponytail with dark roots
Clothing: black Nike sports bra, high-waisted leggings, white trainers
Location: modern gym, squat rack background, mirror reflection
Action: wiping sweat with towel, confident smile, post-workout glow
Camera: Sony A7IV, 50mm lens, f/1.8, shallow depth of field
Style: photorealistic, Instagram fitness aesthetic, slight grain
Lighting: golden hour window light + overhead gym fluorescents
```

### Prompt Templates by Content Type

**Gym/Fitness Content**:
```
[CHARACTER_NAME], [BODY_TYPE], at the gym, [EXERCISE_ACTION], wearing [ATHLETIC_WEAR], sweat on skin, motivational energy, gym equipment in background, mirror selfie angle, photorealistic, fitness photography, 85mm lens --ar 9:16
```

**Lifestyle/Casual Content**:
```
[CHARACTER_NAME], casual street style, [OUTFIT], walking through [LOCATION], candid moment, natural laughter, golden hour lighting, urban background, photorealistic, lifestyle photography, 35mm lens --ar 4:5
```

**Professional/Authority Content**:
```
[CHARACTER_NAME], professional attire, [OUTFIT], sitting at [LOCATION], confident posture, direct eye contact, clean minimal background, studio lighting, photorealistic, editorial portrait, 85mm lens --ar 1:1
```

### Negative Prompts (Prevent Common Issues)

Always include for photorealistic influencers:
```
ugly, deformed, blurry, bad anatomy, disfigured, poorly drawn face, mutation, mutated, extra limbs, extra fingers, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, cross-eyed, mutated hands, polar lowres, bad face, cloned face, cropped, out of frame, oversaturated, overexposed
```

---

## Content Generation at Scale

### Batch Content Workflow

**Weekly Generation Session (3-4 hours, produces 2 weeks of content)**:

1. **Plan content calendar** (30 min) - Map 14 posts to content pillars
2. **Generate base images** (90 min) - Create 20-30 variations, select best 14
3. **Edit and enhance** (60 min) - Touch-ups, add text overlays, branding
4. **Write captions** (30 min) - Batch write with hooks and CTAs
5. **Schedule posts** (30 min) - Upload to scheduler (Later, Buffer, or native)

### Content Pillar Distribution

For a balanced feed that grows AND monetizes:
- **40% Value/Educational** - Tips, how-tos, educational carousels (drives saves)
- **30% Lifestyle/Relatable** - Behind-the-scenes, daily life, personality (drives follows)
- **20% Trending/Entertainment** - Trending sounds, viral formats, memes (drives reach)
- **10% Promotional** - Product mentions, CTA to bio link, testimonials (drives sales)

### Quality Checklist Before Posting

Every image must pass:
- [ ] Face matches reference (same person recognizably)
- [ ] Hands look natural (5 fingers, normal proportions)
- [ ] Lighting is consistent with stated aesthetic
- [ ] Background isn't blurry or distorted
- [ ] No text/artifacts in the image unless intentional
- [ ] Matches niche expectations (gym photo looks like a real gym)
- [ ] Would you double-tap if you saw it in your feed?

### Video Content Generation

For Reels/TikToks with AI influencers:

**Image-to-Video Tools**:
- **Kling AI**: Upload static image, prompt motion (best quality)
- **Runway Gen-3**: Image to video with motion controls
- **Higgsfield**: Purpose-built for viral AI influencer video

**Video Prompt Template**:
```
[CHARACTER_NAME] from reference image, [ACTION - walking/talking/gesturing], smooth natural motion, maintaining exact same face and features from reference, photorealistic, cinematic lighting, 24fps film grain
```

**Lip-Sync Talking Videos**:
- **HeyGen**: Upload image + script, generates talking head
- **D-ID**: Similar, more corporate feel
- **Synthesia**: Professional, multi-language support
- **Creatify**: 140+ voices, emotional tags, best for marketing

**Workflow**: Generate static image → Upload to video tool → Add script/voice → Generate 5-15 second clip → Edit in CapCut with captions
