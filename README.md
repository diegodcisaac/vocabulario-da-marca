<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Vocabulário da Marca e a frase: Uma página com a palavra certa para cada coisa, combinada entre você e a IA. À direita, a ursa Chocolat abraça um pote com três etiquetas diferentes e segura a vermelha">
</picture>

# Vocabulário da Marca

**A mesma oferta tem três nomes? Combine com a IA qual palavra vale e saia com uma página para colar em qualquer conversa.**

[English version](README.en.md)

O site diz "avaliação", o Instagram diz "aula experimental" e o cliente pergunta pela "aula teste". Cada pessoa da equipe escolhe um nome, e a IA inventa mais um.

Aqui você cola alguns textos da marca. A IA mostra onde as palavras se confundem e ajuda a resolver, uma por vez. No fim, cada coisa tem um nome, com a palavra que o cliente usa ao lado.

## Veja funcionando

A dona de um estúdio de pilates colou o site, o Instagram e uma mensagem de cliente. O caso é inventado.

> **IA:** Parecem três nomes para a mesma visita. Para conferir: alguém marcou pelo site e chegou hoje. O que acontece na primeira meia hora?
>
> **Ela:** Ih, não é a mesma coisa. Primeiro eu converso e olho a postura, isso é de graça. A aula é outro dia, e é paga. Todo dia alguém chega achando que a aula é de graça.

Eram duas coisas. Uma delas ficou assim na página:

> **Primeira aula**: aula avulsa e paga, para quem já fez a **avaliação**.
> - O cliente diz: "aula teste" (WhatsApp)
> - Evitar: aula teste e aula experimental, porque dão a entender que é de graça.

[Leia a conversa inteira](skills/vocabulario-da-marca/exemplos/pilates-conversa.md) ou veja [a página que saiu dela](skills/vocabulario-da-marca/exemplos/pilates-vocabulario.md).

## Experimente

Copie um destes e complete:

- "Cada um aqui chama o nosso produto de um jeito. Me ajuda a escolher. Seguem o site, um post e uma mensagem de cliente:"
- "A IA vive trocando o nome do que eu vendo. Vamos montar o vocabulário da marca:"
- "Este é o nosso vocabulário. Confere se este texto usa as palavras certas:"

Uma mensagem de cliente ajuda muito. Apague nome e telefone antes de colar.

## O que você recebe

![Chocolat ao lado de objetos em fila, cada um com uma etiqueta vermelha igual](assets/chocolat-cena.jpg)

1. Uma página com as palavras da marca, o que cada uma quer dizer e quais evitar.
2. As frases dos seus textos que mudam, já com a troca.
3. O registro das decisões difíceis de desfazer, com o motivo e o que foi descartado.
4. O que ficou em aberto, e quem sabe a resposta.

Cole a página no começo de uma conversa com a IA, ou guarde nas instruções do projeto. Ela também serve para quem acabou de entrar na equipe.

## O que ela não faz

- **Não cria nome do zero.** Ela escolhe entre as palavras que já circulam.
- **Não define tom de voz nem posicionamento.** Se isso ainda está em aberto, ela avisa.
- **Não inventa fala de cliente.** Se ninguém sabe como o cliente chama, a página diz isso.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `vocabulario-da-marca` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa e cole os seus textos.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/vocabulario-da-marca
/plugin install vocabulario-da-marca@vocabulario-da-marca
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/vocabulario-da-marca -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Créditos

O método vem da [`domain-modeling`](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling), de Matt Pocock, que ajuda equipes de software a usar uma palavra só para cada coisa. Aqui ele foi levado para marca. O que é dele e o que mudou está em [CREDITOS.md](CREDITOS.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
