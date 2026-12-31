# Alina's look

**Status: draft for the user's review** (2026-12-31). The user approved the tool and one $5 top-up; the traits marked "Suggested" are still open. No image has been generated and nothing has been paid yet. `creator-bible.md` has the final decisions.

## 1. Image tool

**Now the fallback:** the user has since chosen to try open-source tools on their Mac first (see `local-setup.md`). The character sheet and prompts below still apply; the wording may need adjusting for another model.

**Approved: Nano Banana 3, used in the browser through Google AI Studio.** The smallest usual top-up is $5, and it should cover the whole look.

**How this was checked:** the network settings of this session blocked every official page tried (Google, fal, Black Forest Labs, Higgsfield). So **every fact below was read only through search summaries**. "Official" means the summary came from the company's own site; "third party" means it didn't. Check the live page before paying.

| | **Nano Banana 3 (Google AI Studio)** | **FLUX.2 [max] (Black Forest Labs)** | **Higgsfield Starter** |
|---|---|---|---|
| Price | $0.034 per 1K image, $0.050 at 2K. No free tier. [Official](https://ai.google.dev/gemini-api/docs/pricing) | From $0.07 for the first megapixel, $0.03 for each extra one, references probably included in the count. [Official](https://bfl.ai/pricing), but its pages disagree | $19 a month, 270 credits. 25 credits to train a face, then 0.125 per image. [Official blog](https://higgsfield.ai/blog/higgsfield-pricing-explained) |
| Least you can pay | Usually $5, prepaid. Varies by region. Expires after 12 months, non-refundable. [Official](https://ai.google.dev/gemini-api/docs/billing) | Not found | $19. Credits reset every month |
| Keeping one face | Up to 4 character images and 10 object images per request. [Official](https://ai.google.dev/gemini-api/docs/image-generation). Google says consistency is "not always perfect". [Model card](https://deepmind.google/models/model-cards/nano-banana-3/) | Up to 8 reference images. [Official](https://docs.us.bfl.ai/guides/prompting_unified_reference) | Trains on 20 to 80 photos. Meant for real people who gave permission; it points invented characters to its AI Influencer Studio instead |
| Commercial use | Google claims no ownership of the output, and the terms describe professional and business use. [Official](https://ai.google.dev/gemini-api/terms). No sentence plainly saying "commercial use allowed" was seen | Hosted version has its own commercial terms, not read. The downloadable [dev] version is non-commercial | Included in paid plans. Ownership terms not found |
| On a Mac | Browser only, nothing to install | Browser playground or API | Browser only |
| Estimated cost of the look | **About $3, inside the $5** | About $10 | $19 |

**Estimate:** 40 drafts at 1K and 12 finals at 2K, each with up to 4 reference images. Allowing for reference images and the model's own "thinking", I assumed $0.05 per draft and $0.09 per final: $2.00 + $1.08 = **$3.08**. FLUX assumes four 1-megapixel references per image: about $0.19 per draft and $0.22 per 2-megapixel final. Real costs will differ; record them after the first few images.

**Against the $50:** $5 for the look plus the bible's $38 video estimate is $43, leaving about $7 for voice, tax and mistakes. That is tight. Higgsfield plus the same video estimate would be $57, unless its credits replaced part of the video cost.

**Why this one:** lowest commitment, no subscription, and it accepts Alina and a real product photo in the same request, which is what the videos need.

**Worth knowing**
- **AI marking:** Google says each image carries an invisible SynthID watermark and content credentials. Leave both in place. They don't replace the visible AI label.
- **Alternative: the same model on fal.ai**, at roughly 18% more. If fal is later chosen for video, one balance could cover both. Its $10 minimum top-up is third-party information.
- **Possible saving:** Google says Google AI Pro and Ultra subscribers can also use the model in AI Studio. If the user already pays for one, the $5 may not be needed.
- **Billing:** turn off automatic top-up. Forum users report surprise charges after linking a paid key.

## 2. Character sheet

**Decided** comes from the bible. **Suggested** needs the user's approval.

| Trait | Description | Status |
|---|---|---|
| Name | Alina Serra | Decided |
| Age | 28, always clearly adult | Assumed; no objection so far |
| Overall | Conventionally attractive, ethnically ambiguous, effortless | Decided |
| Hair | Long dark waves | Decided |
| Hair detail | Very dark brown, loose waves to mid-chest, slightly off-centre parting, a few flyaways | Suggested |
| Skin | Warm medium | Decided |
| Skin detail | Visible pores, fine lines when she smiles, natural unevenness | Suggested |
| Eyes | Light hazel | Decided |
| Eye detail | Almond-shaped, slightly wide-set | Suggested |
| Face shape | Soft oval, defined but not sharp jaw | Suggested |
| Brows | Full, natural, the left one slightly higher | Suggested |
| Nose | Straight, with a softly rounded tip | Suggested |
| Mouth | Medium-full lips. A big, open smile, slightly higher on one side | Suggested |
| Beauty mark | Small, on her left cheek. Just part of her face | Decided |
| Beauty mark position | Her own left, so on the right of the picture when she faces the camera. Level with the bottom of the nose | Suggested |
| Build | Average, healthy, natural posture | Suggested |
| Hands | Short, neat nails, clear or no polish | Suggested; keeps attention on the product |
| Everyday outfit | White tee, jeans, small gold hoops | Decided |
| Outfit detail | Plain crew neck, straight mid-blue jeans, no logos | Suggested |
| Makeup | Minimal, everyday | Suggested |
| Expression | Warm, playful, relaxed | Decided |
| Setting | Lived-in, tidy home with daylight and plain surfaces | Suggested |

**Fixed in every image:** face shape, eyes, brows, nose, mouth, skin tone, hair colour and length, beauty mark.
**Can change:** clothes, hair up or down, setting, light, expression.

**Limits:** an invented adult. Never name a real person in a prompt, upload a stranger's photo as a face reference, or aim for a lookalike. Everyday clothes and natural poses only; nothing sexualised.

## 3. First image prompts

Prompts include the suggested traits. Change them if the user rejects any. Step A is approved, within the $5.

### Step A: find the face (text only, 1K, 4:5, about 8 tries)

> A realistic, unretouched phone photo of an original fictional adult woman, 28 years old, head and shoulders, facing the camera. Soft oval face, defined but not sharp jaw. Light hazel, almond-shaped, slightly wide-set eyes. Full natural eyebrows, her left one slightly higher. Straight nose with a softly rounded tip. Medium-full lips in a relaxed, closed-mouth smile. Warm medium skin with visible pores and natural unevenness. One small beauty mark on her left cheek, on the right side of the picture, level with the bottom of her nose. Very dark brown hair in long loose waves to mid-chest, slightly off-centre parting, a few flyaways. Plain white crew-neck T-shirt, small gold hoop earrings, minimal makeup. Soft daylight from a window, plain light wall, eye-level camera. She looks like an everyday person with her own distinct face. No text or logos.

The user picks one. That image becomes **Reference 1**.

### Step B: build the reference sheet (attach Reference 1, 1K)

Start every prompt in this step with:

> Use the attached image as the same fictional adult woman. Keep her face shape, eyes, eyebrows, nose, mouth, skin tone, hair colour, hair length and beauty mark exactly the same. The beauty mark stays on her left cheek. Do not mirror the image. Realistic, unretouched phone photo, plain light wall, soft daylight.

Then add one line:

1. **Smile:** "Head and shoulders, facing the camera, a big, open, genuine smile, slightly higher on one side, with fine lines around her eyes."
2. **Turned to show her left cheek:** "Head and shoulders, her head turned about 45 degrees so her left cheek and the beauty mark face the camera, relaxed expression."
3. **Turned to show her right cheek:** "Head and shoulders, her head turned about 45 degrees so her right cheek faces the camera. The beauty mark is out of view, and there is no mark on her right cheek."
4. **Full length:** "Full-length, standing naturally, arms relaxed, plain white crew-neck T-shirt, straight mid-blue jeans, plain white trainers, small gold hoops."
5. **Hands:** "Waist up, both hands open at chest height as if explaining something, five natural fingers on each hand, short neat nails."

Approve the best of each, then place them with Reference 1 on one page on the Mac with free tools. Redo the approved ones at 2K only if the detail is needed.

### Step C: test her in real situations (attach up to 4 approved images)

Use the same opening as Step B, but replace "plain light wall, soft daylight" with the setting below.

1. **Phone in hand:** "Waist up at a tidy kitchen table in morning light. She holds a plain, unbranded black phone beside her face with the screen towards the camera and smiles. The phone is in sharp focus and is the main subject."
2. **Desk item:** "At a simple wooden desk near a window. She leans in slightly and points at a plain, unbranded phone stand in the foreground, without covering it. The stand is large in the frame and in sharp focus."
3. **Different clothes and light:** "Sitting on a sofa in the evening under a warm lamp, wearing a plain dark green knit jumper, hair loosely tied back, looking at the camera with a small, playful smile."

These use plain placeholder objects. Real samples must start from real product photos, used with permission.

## 4. Check before approving

- [ ] She is clearly an adult and looks like the same person in every image.
- [ ] The beauty mark is the same size, in the same place, on her left cheek.
- [ ] Light hazel eyes, same brows, nose and hair length.
- [ ] Hands and teeth look natural.
- [ ] Skin looks real, not polished.
- [ ] In product shots, the eye goes to the product first.
- [ ] No text, logos or recognisable brands.
- [ ] She doesn't look like anyone the user recognises. If she does, start Step A again.

**Stop rule:** if the face still drifts after the first 40 images, or $4 is spent, stop and review before paying for anything more.
