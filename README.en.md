<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Vocabulário da Marca and the line: A single name for each of the brand’s products, services and promises. On the right, Chocolat the bear hugs a jar with three different tags and holds the red one">
</picture>

# Vocabulário da Marca

**Standardize the brand's terminology: one name for each product, service or promise, recorded on a page that the team and the AI can consult.**

[Versão em português](README.md)

> **Language note.** The name means "brand vocabulary". The skill and its examples are written in Brazilian Portuguese.

The site says "assessment", Instagram says "trial class", and the customer asks for the "test class". When the brand does not define the term, each person on the team chooses a name, and the AI adds another.

Vocabulário da Marca is a skill, a package of instructions for AI agents. You send a few texts, the AI identifies the conflicting terms and helps resolve them, one at a time. At the end, each item has an official name, accompanied by the word the customer uses.

## Example

The owner of a Pilates studio sent the site, the Instagram content and a customer message. The case is fictional.

> **AI:** These look like three names for the same visit. To check: someone booked through the site and arrived today. What happens in the first half hour?
>
> **Owner:** Oh, it's not the same thing. First I talk with them and look at their posture, and that's free. The class is on another day, and it's paid. Every day someone arrives thinking the class is free.

They were two services. One of them looked like this on the page:

> **First class** (*primeira aula*): a single paid class, for people who have already had the **assessment** (*avaliação*).
> - The customer says: "test class" (WhatsApp)
> - Avoid: test class and trial class, because they suggest that it is free.

Read the [full conversation](skills/vocabulario-da-marca/exemplos/pilates-conversa.md) or the [resulting page](skills/vocabulario-da-marca/exemplos/pilates-vocabulario.md), both in Portuguese.

## Deliverables

![Chocolat next to a row of objects, each with an identical red tag](assets/chocolat-cena.jpg)

1. A page with the brand's terms, the definition of each one and the words to avoid.
2. The sentences in your texts that need to change, already corrected.
3. A record of the decisions that are hard to reverse, with the reason and the discarded alternatives.
4. The open questions and who can answer them.

Include the page at the start of a conversation with the AI or in the project instructions. It also guides people who have just joined the team.

## How to use it

Send the texts and adapt one of these requests:

- "Everyone here calls our product something different. Help me choose. Here are the site, a post and a customer message:"
- "The AI keeps changing the name of what I sell. Let's build the brand vocabulary:"
- "This is our vocabulary. Check whether this text uses the right words:"

Include at least one customer message, because it shows the terms the audience uses. Before you send it, remove names and phone numbers.

## Limits

- **Creating names is out of scope.** The skill chooses among the terms already in circulation.
- **Tone of voice and positioning must already be defined.** If they are still open, the skill says so.
- **No customer quote is invented.** When nobody knows which term the customer uses, the page records that gap.

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/vocabulario-da-marca), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `vocabulario-da-marca` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and send the texts.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/vocabulario-da-marca
/plugin install vocabulario-da-marca@vocabulario-da-marca
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/vocabulario-da-marca -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## Credits

The method comes from [`domain-modeling`](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling), by Matt Pocock, which helps software teams use a single word for each concept. This skill applies the principle to brands. [CREDITOS.md](CREDITOS.md) (in Portuguese) records what belongs to the original author and what changed.

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
