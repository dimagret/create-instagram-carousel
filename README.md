# Create Instagram Carousel

Production-oriented Codex skill for creating Instagram carousels from a topic or brief.

The workflow is copy-first: it prepares the full slide script, finds one external visual reference, generates exactly five cover variants, pauses for an A-E choice, and then creates the remaining slides with embedded text and a QA report.

## Install

Ask your Codex-compatible agent:

```text
Install the skill from https://github.com/dimagret/create-instagram-carousel/tree/main/create-instagram-carousel
```

Or use the Codex skill installer:

```text
$skill-installer Install the skill from repository dimagret/create-instagram-carousel, path create-instagram-carousel.
```

After installation, invoke it with:

```text
$create-instagram-carousel Create an Instagram carousel about [your topic].
```

## Requirements

The host agent must support Codex/Agent Skills and provide tools for web or image-reference search, image generation, local file output, and image inspection. Without those tools, the copy stage can still run, but full visual production may be limited.

## Important validation note

The workflow and packaging have been validated. A complete real-world image-generation pilot is still recommended before relying on automatic Cyrillic typography, cross-slide visual consistency, or AI-slop detection in production.

## License

MIT.
