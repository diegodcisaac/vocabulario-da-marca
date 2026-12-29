<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Vocabulário da Marca and the line: One page with the right word for each thing, settled between you and your AI. On the right, Chocolat the bear hugs a jar with three different tags and holds the red one">
</picture>

# Vocabulário da Marca (Brand Vocabulary)

**Does the same offer have three names? Settle on one with your AI and leave with a page you can paste into any chat.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese.

## What it does

![Chocolat next to a row of objects, each with an identical red tag](assets/chocolat-cena.jpg)

You paste a few brand texts and a customer message. The AI shows where the words clash and helps you settle them one at a time, using small real-life scenes to check whether two names mean one thing or two. You leave with one page: each term, what it means, what customers call it and which words to avoid. Decisions that are hard to undo are recorded with the reason and the option you turned down.

See [an invented conversation](skills/vocabulario-da-marca/exemplos/pilates-conversa.md) and [the page it produced](skills/vocabulario-da-marca/exemplos/pilates-vocabulario.md) (in Portuguese).

## Installation

In Claude Code:

```
/plugin marketplace add diegodcisaac/vocabulario-da-marca
/plugin install vocabulario-da-marca@vocabulario-da-marca
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/vocabulario-da-marca -g
```

In the Claude app, compress the `skills/vocabulario-da-marca` folder and upload it. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Credits and license

Adapted from Matt Pocock's [`domain-modeling`](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling). Details in [CREDITOS.md](CREDITOS.md) (in Portuguese). Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE).
