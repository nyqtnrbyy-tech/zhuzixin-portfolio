# Unified Bilingual Prompt Templates & Multi-Model Adapters (v3)

Built from real A/B testing across **Nano Banana Pro / 2.1 High Thinking**,
**Jimeng SD5.0 Pro**, **Doubao SD5.5**, **GPT Image**, **Midjourney**, and
**Flux**.

---

## 1. Two Selectable Atmosphere Locks (Built on the EXACT Same Soft Foundation)

**CRITICAL RULE (v4.0)**: BOTH Style 1 and Style 2 share the **EXACT SAME
Golden Soft-Focus Optical Foundation** (Black Pro-Mist 1/2, low contrast,
lifted milky shadows with zero harsh black, creamy highlight roll-off, smooth
velvety matte surfaces with subtle backlit translucent glow). Style 2 NEVER
overwrites Style 1 and NEVER creates harsh contrast or monochrome color washes.

### Style 1 — 素雅白雾柔和风 (Classic Soft White-Mist · 宣纸留白底雾)
*Best for ultra-timeless, clean, neutral-mist cohesion across long series.*
```text
Soft-focus poetic cinematic fantasy film still, shot through a Black Pro-Mist 1/2 diffusion filter. Low contrast, lifted milky shadows with zero harsh black, creamy highlight roll-off, smooth velvety matte surfaces with subtle backlit translucent glow, clean minimalist large-plane composition, cohesive muted Morandi pastel color grading of pale misty celadon-grey, [SOFT VELVETY HERO PASTEL HUE], warm ivory white, and creamy mist, airy dreamy atmosphere, soft diffused daylight, gentle halation.
```

### Style 2 — 冷暖光雾微对冲 (Cool-Warm Poetic Haze · 留白底雾 + 局部冷暖微光)
*Preserves the exact same creamy softness while adding subtle 15%–25% cool-warm
light/mist breathing contrast—NEVER monochrome same-color fog!*

- **Branch 2A — Cool Plants (紫藤 / 绣球 / 蓝莲)**:
```text
Soft-focus poetic cinematic fantasy film still, shot through a Black Pro-Mist 1/2 diffusion filter. Low contrast, lifted milky shadows with zero harsh black, creamy highlight roll-off, smooth velvety matte surfaces with subtle backlit translucent glow, clean minimalist large-plane composition, refined cool-warm pastel color balance: clean pale misty celadon-grey water and neutral milky low mist contrasted gently by a soft warm creamy-ivory and pale butter-gold sunlit glow filtering from the upper sky, illuminating delicate [COOL HERO PASTEL PLANT], airy dreamy atmosphere, soft diffused daylight, gentle halation.
```

- **Branch 2B — Warm Plants (桂花 / 银杏 / 芦苇 / 丹枫)**:
```text
Soft-focus poetic cinematic fantasy film still, shot through a Black Pro-Mist 1/2 diffusion filter. Low contrast, lifted milky shadows with zero harsh black, creamy highlight roll-off, smooth velvety matte surfaces with subtle backlit translucent glow, clean minimalist large-plane composition, refined cool-warm pastel color balance: cool airy pale slate-blue distant mountains and calm misty pale celadon-blue water providing cool breathing space against a soft warm creamy-champagne sunlit haze glowing around the [WARM HERO PASTEL PLANT], airy dreamy atmosphere, soft diffused daylight, gentle halation.
```

- **Branch 2C — White / Pale-Jade Plants (铃兰 / 水仙 / 玉兰 / 白荷 / 竹)**:
```text
Soft-focus poetic cinematic fantasy film still, shot through a Black Pro-Mist 1/2 diffusion filter. Low contrast, lifted milky shadows with zero harsh black, creamy highlight roll-off, smooth velvety matte surfaces with subtle backlit translucent glow, clean minimalist large-plane composition, refined cool-warm pastel color balance: translucent cool pale celadon-aqua water and soft airy mist warmed gently by a delicate halo of [PALE BUTTER-CREAM / HONEY-AMBER / SOFT BLUSH] sunlit morning haze around the glowing [WHITE/PALE-JADE HERO PLANT], airy dreamy atmosphere, soft diffused daylight, gentle halation.
```

### Universal Chinese Grade Lock (Adapt Style 1 or Style 2)
```text
柔焦电影感实拍奇幻画面，黑柔滤镜朦胧柔光质感，低反差低对比，暗部柔和抬高无死黑，奶油般顺滑高光过渡，大块面丝绒哑光与半透明逆光微光，构图极简干净留白。全片统一莫兰迪低饱和柔和色调（[风格1：淡青灰柔雾+主色+乳白轻雾 / 风格2：冷暖微对冲柔雾，如清透淡青静水配暖奶油晨光，或冷青远山配局部暖香槟光晕]），柔和漫射自然光，梦幻轻盈治愈氛围，16:9宽银幕电影画面。
```

---

## 1.5 Default Protagonist & 4-Season Classical Hanfu Snippets (默认女生古装词库)

Always default to **graceful young East Asian women** (`young East Asian woman /
women`) and automatically match Hanfu silhouette to the theme's season:

- **春 (Spring)**: `wearing lightweight spring Song Dynasty sheer chiffon Hanfu in pale ivory and [SOFT THEME PASTEL] with flowing wide sleeves and drifting translucent silk ribbons`
- **夏 (Summer)**: `wearing ultra-sheer airy summer gossamer silk Hanfu in warm ivory and pale celadon with weightless floating wide sleeves and delicate sheer silk ribbons`
- **秋 (Autumn)**: `wearing layered autumn flowing silk Hanfu in warm cream-ivory paired with a lightweight translucent gauze outer cloak in [SOFT AUTUMN PASTEL] and a trailing silk sash`
- **冬 (Winter)**: `wearing graceful winter Song Dynasty silk Hanfu in warm ivory and [SOFT WINTER PASTEL] paired with a flowing translucent sheer cream-white cloak with a delicate soft fur-trimmed collar (or gossamer silk head veil, lightweight silhouette, never bulky)`

---

## 2. Clean Per-Shot Assembly Formula (Keep Concise!)

Avoid stacking 10+ textures or micro-details. Stick to **4 clean sentences**:
1. **Series Grade Lock** (identical across every shot in the series).
2. **Shot Framing & Subject-Native Architecture** (derived from the subject's
   own physical "bone", large smooth planes, max 2–3 smooth materials).
3. **Figures & Native Action** (2–4% scale for wide shots; matched archetype—
   Wuxia martial artist, playful climber, flutist, or maiden—doing an action
   native to this subject).
4. **Soft Atmospheric Depth** (creamy low mist, sunlit volumetric shafts, faint
   pale ink-wash mountains, zero dense clutter).

---

## 3. Multi-Model Calibration Guide (Real Test Findings)

| Model / Platform | Observed Behavior | How to Prompt It for Maximum Softness & Continuity |
| :--- | :--- | :--- |
| **Nano Banana (Pro / 2.1)** | Very literal; **EN prompts easily turn gritty/high-contrast** if words like `ravine`, `gnarled`, `ice crystals`, `crisp` appear; in close-ups it shrinks giant overhead petals into cute "flower umbrellas" or reverts background blooms to normal tree size. | Use **soft diffusion keywords** + **edge-to-edge architectural cropping** (`stretching edge-to-edge completely beyond top and side frame borders, cropped off-frame, no flower stem, not an umbrella, single element 5x taller than the pavilion`). |
| **即梦 SD5.0 Pro (Jimeng)** | **Best wide-to-close-up visual unity** when prompted in English with the v2/v3 Series Grade Lock; smoothly crops giant overhead canopies like cinema vaults. | Prefer **English v3 prompts** as primary engine for a whole video; avoid `超高清细节` and `冰晶`. |
| **豆包 SD5.5 (Doubao)** | **Outstanding cinematic facial realism & translucent veil/robe lighting** in close-ups, but can drop background brightness into darker moody slate shadows if unanchored. | Explicitly reinforce `bright high-key pale misty background, lifted shadow fill, zero dark grey/black shadows, no dark trees` so close-ups stay seamlessly matched to bright wide shots. |
| **SD5.0 Flash (即梦 / 豆包)** | Higher randomness; portraits lean toward glossy studio makeup & smaller photo-booth flower props. | Add `muted natural lip tone, no studio retouching, colossal structure extending far past frame edges`—or reserve Flash for quick drafts and render finals in **即梦 5.0 Pro** / **豆包 SD 5.5**. |
| **GPT Image** | **Best natural grasp of poetic Chinese softness** (`朦胧、柔焦、宋韵、轻雾`), naturally unifies palette and softens transitions. | Keep Chinese poetic and uncluttered; add `极简干净大块面、水面平静无杂乱浪花、无过多细碎噪点`. |
| **Midjourney (v6 / v7)** | Default can lean painterly; `--style raw` can make it too harsh/gritty. | Use `--ar 16:9 --stylize 200` (**omit `--style raw`** for soft dreamy cohesion; use `--sref` from your best Hero Shot across all other shots). |
| **Flux** | Follows spatial scale and lighting strictly. | Explicitly specify `"tiny figures occupying 3% of the frame"`, `"lifted pale shadows, zero pure black"`, and repeat the exact color grade block in every shot. |

---

## 4. Production Pro-Tips for 100% Same-Film Continuity
When generating a 6-shot or 13-shot video storyboard in **Jimeng / Nano Banana / Doubao / Midjourney / LibTV**:
1. **Prefer English Prompts on Nano Banana, Jimeng 5.0 Pro & Doubao SD 5.5**: Cinematography softness terms (`Black Pro-Mist 1/2 diffusion filter`, `lifted shadows`, `creamy highlight roll-off`, `velvety matte`) map far more precisely in English training data, yielding superior visual unity.
2. **Botanical Morphology vs. Monumental 3D Depth Rule**:
   - On **branch clusters or mid-distance flowers**, specify exact species
     morphology (e.g., `clusters of five-petaled plum blossoms on a snow-veiled
     branch`).
   - On **single 20m–50m monumental backdrop blossoms or multi-tier platforms**,
     **DO NOT force flat `five-petaled` icons or floating stacked flowers**—they
     render as flat 2D stickers or gravity-defying floating platforms! Always
     give monumental blooms **sculptural 3D layered depth, organic stems/branches
     anchoring multi-tier canopies into misty water, foreground dock/mist depth,
     and hazy distant hills across both sides of the horizon**.
3. **Close-Up Portrait Softness Guardrail**: For medium/close-up character shots, anchor `delicate natural classical light makeup, soft diffused skin under Black Pro-Mist halation, serene understated gaze` to avoid modern glossy influencer-retouched faces.
4. **1+1 Reference Lock**: Generate ONE flagship wide shot (Style/Color Reference) + ONE flagship close-up portrait (Character Reference), then use both as reference anchors across the remaining shots on a single primary engine to cut randomness by 80%+.

---

## 5. Strict Negative Prompt Guardrails (v3)

- **English**:
  `harsh contrast, crushed black shadows, dark moody grimdark tones, jagged rocks, stone cliffs, mountain gorge, rough gnarled dark bark, chunky glacier ice, sparkling glitter noise, frothy splashing water, bright swimming-pool cyan, dense cluttered jungle leaves, sharp HDR look, flower umbrella prop, banana leaf, lotus leaf (unless lotus theme), anime, 2d illustration, cartoon, plastic 3d render, oversaturated neon, heavy bulky modern clothes, watermark, text`
- **中文**:
  `高对比高反差，死黑阴影，暗黑压抑色调，嶙峋岩石悬崖峡谷，粗糙黑树皮，尖锐冰块冰渣，杂乱细碎闪点，剧烈白浪水花，刺眼泳池青蓝，密密麻麻杂乱树叶，锐化HDR质感，玩具花伞道具，芭蕉叶，二次元动漫，扁平插画，塑料3D渲染，高饱和霓虹色，厚重现代服饰，文字水印`

---

## 6. Production-Grade I2V Video Prompt Spec (图生视频时长、节奏与严格限制规范)

Every I2V prompt MUST explicitly declare **Duration, Micro-Beat Timeline,
Single-Axis Camera Limit, and Strict Anti-Morphing Constraints**:

- **Standard Clip Specs**:
  - **Duration**: `5s` per shot (recommended usable cut: `3.5s–4.5s`; avoid `10s`
    clips which cause identity/geometry drift in misty scenes).
  - **Framerate & Ratio**: `24fps`, `16:9` widescreen.
  - **Motion Intensity**: Low-to-Medium (`0.3–0.4` / 可灵与即梦选低中运动幅度).
  - **Anchor Mode**: First-Frame Image-to-Video (首帧图生视频).
- **Mandatory Prompt Structure**:
  1. `[Duration & Camera Limit]`: `5-second single continuous shot, no cuts.
     Ultra-slow single-axis [push-in / lateral glide / tilt-up], total camera
     travel under 10%, smooth constant speed with zero shake or acceleration.`
  2. `[0–2s & 2–5s Micro-Beats]`: Split subtle actions cleanly across `0–2s`
     and `2–5s` so the model never rushes or freezes.
  3. `[Secondary Physics]`: Flowing sheer silk sleeves/ribbons, slow drifting
     mist, expanding water ripples, rising tea steam, parallax petals/snow.
  4. `[Strict Constraints / 严禁项]`: `Strict constraints: giant botanical
     structures and architecture remain completely solid and static without
     melting, breathing, or warping; maintain exact facial identity, hand
     anatomy, and costume design from the first frame; no sudden large limb
     movements, no turning away from camera, no morphing objects, no flickering
     mist or lighting shifts.`
- **Standard I2V Negative Prompt**:
  `stiff frozen statue, sudden fast camera movement, zoom-and-pan combo, scene cut, melting or breathing giant flowers, warping petals, morphing fingers, extra limbs, distorted face, flickering fog, sudden exposure flicker, jerky frame drops`
