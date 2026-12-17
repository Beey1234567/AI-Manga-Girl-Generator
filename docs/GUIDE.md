# AI Manga Girl Generator

Design your own manga or anime heroine and get new pictures of her whenever you ask. Runs in the browser, adults only.

> **What this is:** a guide to making your own manga-style character with [Joi AI](https://dchai.in/g/github.com/ss), a browser platform for 18+ AI characters.
> **What this is not:** a manga reader, an anime downloader or a mirror of any site. No manga or anime is hosted here; the only code is a small prompt builder that prints text. Last checked: December 2026.

## Prompt builder

`prompt_builder.py` in the repository root prints ready-made requests from `prompts.json`. It needs Python 3.8 or newer and nothing else.

```text
python prompt_builder.py -n 3
python prompt_builder.py --list
python prompt_builder.py --set outfit="black evening dress"
```

Every request describes an adult character (25+), and that part cannot be changed with `--set`.

## Why make your own

Reading manga, you get the heroine the author drew. Here you decide everything: her look, her style, her personality, and the scenes you ask her to appear in. Each new picture comes from the same character, so she stays recognisable from one request to the next.

- **Anime style or realistic,** picked in the character creator.
- **Personality that sticks:** shy, sarcastic, bossy, sweet; she remembers what you talked about.
- **Pictures on request** right in the chat, plus short videos.
- **No install, no GPU:** a browser on your phone or computer is enough.

## Your heroine in five steps

1. [Open Joi AI](https://dchai.in/g/github.com/ss) and sign up (18+).
2. In **Create AI**, pick the **anime** style and a gender.
3. Set her look: hair, eyes, body type, signature outfit.
4. Give her a personality from the [archetype table](#archetypes) below.
5. Start chatting, then ask for her first picture using the [style word bank](#manga-style-word-bank).

## Archetypes

All characters are adults. Write the age (25 or older) into the character description.

| Archetype | Personality in one line | Signature look idea |
| --- | --- | --- |
| Tsundere | Acts cold, secretly cares | High ponytail, crossed arms, sharp eyes |
| Kuudere | Calm, quiet, dry humour | Long straight hair, black turtleneck |
| Onee-san | Confident, teasing, protective | Wavy hair, office blouse, glasses |
| Gyaru | Loud, fun, fashion-obsessed | Tan, bleached hair, layered jewellery |
| Dark elf ranger | Proud fantasy warrior | Silver hair, leather armour, longbow |
| Demon queen | Commanding, dramatic | Horns, crimson gown, throne room |
| Idol | Bubbly on stage, tired off stage | Stage outfit, microphone, spotlights |

## Manga style word bank

Add one style phrase to each picture request:

| Style | Phrase to use |
| --- | --- |
| Classic black-and-white manga | black and white manga panel, screentone shading, ink lines |
| Seinen | detailed ink style, dramatic shadows, mature adult character |
| Full-colour webtoon | full-colour webtoon style, clean lineart, soft gradients |
| 90s anime | 90s anime cel look, film grain, muted colours |
| Modern key visual | anime key visual, vivid colours, cinematic lighting |
| Cover art | manga volume cover composition, bold pose, plain background |

Picture request formula:

```text
[style phrase], [shot] of her [pose], wearing [outfit], [place], [light]
```

Example:

```text
Black and white manga panel, screentone shading, medium shot of her leaning on a rooftop rail,
wearing a long black coat, city at night behind her, rim light from neon signs
```

<div align="center">

**[Try the formula on your own heroine →](https://dchai.in/g/github.com/ss)**

</div>

## Prefer to draw locally?

With an NVIDIA GPU you can run an anime checkpoint such as [Animagine XL 4.0](https://huggingface.co/cagliostrolab/animagine-xl-4.0) in [ComfyUI](https://github.com/Comfy-Org/ComfyUI) or [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge). You get full control over the model, but keeping the same face across pictures takes a character LoRA, which is the part the hosted route does for you. Read each model's license before use.

## Cost

A free account lets you try it with limits. Premium plans cost about $13.99 for 1 month, $20.99 for 3 months or $47.99 for 12 months (third-party reviews, December 2026) and include roughly 1,000 to 1,500 Neurons a month, the in-app currency for pictures and videos. Heavy users buy extra Neuron packs, from about $9.99 for 500.

## FAQ

<details>
<summary><b>Can I read or download manga here?</b></summary>

No. This repository only explains how to create your own character. Read manga on official services that license it.
</details>

<details>
<summary><b>Can I recreate a character from an existing manga?</b></summary>

Design your own instead. Characters from published manga belong to their authors, and many of them are underage, which is never allowed for adult content.
</details>

<details>
<summary><b>Do I need to install anything?</b></summary>

No. It runs in the browser. There is no installer in this repository.
</details>

## Adults only

- 18+ only, and only where adult content is legal for you.
- Characters must be adults: no school settings, school uniforms or childlike looks.
- No content of real, identifiable people without their consent.

## Disclosure

Independent guide, not an official Joi AI repository, and not affiliated with any manga or anime site. Joi AI links here are affiliate links: the author may earn a commission if you subscribe through them, at no extra cost to you.
