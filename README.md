<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Vocabulário da Marca e a frase: Um nome único para cada produto, serviço ou promessa da marca. À direita, a ursa Chocolat abraça um pote com três etiquetas diferentes e segura a vermelha">
</picture>

# Vocabulário da Marca

**Padronize a terminologia da marca: um nome para cada produto, serviço ou promessa, registrado em uma página que a equipe e a IA possam consultar.**

[English version](README.en.md)

O site usa "avaliação", o Instagram usa "aula experimental", e o cliente pergunta pela "aula teste". Quando a marca não define o termo, cada pessoa da equipe escolhe um nome, e a IA acrescenta outro.

O Vocabulário da Marca é uma skill, um pacote de instruções para agentes de IA. Você envia alguns textos, a IA identifica os termos em conflito e ajuda a resolvê-los, um por vez. Ao final, cada item tem um nome oficial, acompanhado da palavra que o cliente usa.

## Exemplo

A dona de um estúdio de pilates enviou o site, o Instagram e uma mensagem de cliente. O caso é fictício.

> **IA:** Parecem três nomes para a mesma visita. Para conferir: alguém marcou pelo site e chegou hoje. O que acontece na primeira meia hora?
>
> **Ela:** Ih, não é a mesma coisa. Primeiro eu converso e olho a postura, isso é de graça. A aula é outro dia, e é paga. Todo dia alguém chega achando que a aula é de graça.

Eram dois serviços. Um deles ficou assim na página:

> **Primeira aula**: aula avulsa e paga, para quem já fez a **avaliação**.
> - O cliente diz: "aula teste" (WhatsApp)
> - Evitar: aula teste e aula experimental, porque dão a entender que é de graça.

Leia a [conversa completa](skills/vocabulario-da-marca/exemplos/pilates-conversa.md) ou a [página resultante](skills/vocabulario-da-marca/exemplos/pilates-vocabulario.md).

## Entregas

![Chocolat ao lado de objetos em fila, cada um com uma etiqueta vermelha igual](assets/chocolat-cena.jpg)

1. Uma página com os termos da marca, a definição de cada um e as palavras a evitar.
2. As frases dos seus textos que precisam mudar, já corrigidas.
3. O registro das decisões difíceis de reverter, com o motivo e as alternativas descartadas.
4. As questões em aberto e quem pode respondê-las.

Inclua a página no início de uma conversa com a IA ou nas instruções do projeto. Ela também orienta quem acabou de entrar na equipe.

## Como usar

Envie os textos e adapte um destes pedidos:

- "Cada um aqui chama o nosso produto de um jeito. Me ajuda a escolher. Seguem o site, um post e uma mensagem de cliente:"
- "A IA vive trocando o nome do que eu vendo. Vamos montar o vocabulário da marca:"
- "Este é o nosso vocabulário. Confere se este texto usa as palavras certas:"

Inclua ao menos uma mensagem de cliente, porque ela mostra os termos que o público usa. Antes de enviar, remova nomes e telefones.

## Limites

- **A criação de nomes está fora do escopo.** A skill escolhe entre os termos que já circulam.
- **Tom de voz e posicionamento precisam vir definidos.** Se ainda estiverem em aberto, a skill avisa.
- **Nenhuma fala de cliente é inventada.** Quando ninguém sabe que termo o cliente usa, a página registra essa lacuna.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `vocabulario-da-marca`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e envie os textos.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/vocabulario-da-marca
/plugin install vocabulario-da-marca@vocabulario-da-marca
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/vocabulario-da-marca -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Créditos

O método vem da [`domain-modeling`](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling), de Matt Pocock, que ajuda equipes de software a usar uma única palavra para cada conceito. Esta skill aplica o princípio a marcas. O arquivo [CREDITOS.md](CREDITOS.md) registra o que é do autor original e o que mudou.

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
