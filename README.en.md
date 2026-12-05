# Xiaohongshu Visual Studio

[中文说明](README.md) · [Skill instructions](SKILL.md)

A reusable AI skill for polished Xiaohongshu covers and multi-page educational posts. It combines seven visual styles, consistent branding, cover approval, page-by-page review, and ordered image delivery.

![Six-style overview](assets/previews/01-06-overview.png)

The overview shows styles 01–06. Style 07 was approved later.

## Styles

| ID | Style | Best for |
|---|---|---|
|01|Swiss editorial grid|Ideas and frameworks|
|02|Apple-inspired light technology|Product and feature launches|
|03|Orange-and-black product explainer|Tutorials and productivity|
|04|Personal IP scrapbook|Education and personal branding|
|05|Google-inspired pastel cards|News and comparisons|
|06|High-contrast bento poster|Recaps and data summaries|
|07|Google-inspired precision dashboard|Tool selection and product updates|

![Approved style 07](assets/previews/07-google-dashboard.png)

## Workflow

Source text → outline and pagination → style and brand selection → cover → user approval → interior pages → visual review and revisions → numbered PNG files and optional ZIP.

This is an instruction-based skill, not a standalone image generator. It requires a compatible assistant and an available image generation tool. It includes no API keys and does not automatically publish posts.

## Installation

Download and extract the repository. Name the folder containing SKILL.md `xiaohongshu-visual-studio` and place it in your assistant’s skill directory, such as `~/.codex/skills/`.

Example request:

```text
Use $xiaohongshu-visual-studio to turn this draft into Chinese Xiaohongshu posts using style 07. Create the cover for approval first.
```

## Personalization

This repository includes the creator’s brand identity and chibi character reference. Other users should copy brand.example.json to their project as brand.json and supply their own identity and character assets. The JSON is a convention read by the assistant, not an executable configuration system.

SKILL.md contains the workflow. references/styles contains individual style recipes; assets contains references. Chinese is the primary language of the production instructions and examples; both project introductions are provided.

## Asset usage

Read [ASSET_USAGE.md](ASSET_USAGE.md). No blanket open-source license is declared. Personal identity assets and third-party references are not automatically licensed for reuse or redistribution. Product names, logos and example statistics are visual context, not verified claims or endorsements.
