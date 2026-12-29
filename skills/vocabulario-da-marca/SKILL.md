---
name: vocabulario-da-marca
description: >-
  Combina com a pessoa que palavra a marca usa para cada coisa e devolve uma
  página de vocabulário para colar em qualquer conversa com IA ou mandar para a
  equipe. Use quando a mesma oferta aparece com nomes diferentes, quando uma
  palavra quer dizer duas coisas, ou quando a pessoa disser "cada um chama de um
  jeito", "a IA troca o nome do meu produto", "qual palavra a gente usa",
  "cliente ou paciente?", "glossário da marca", "vocabulário da marca" ou "por
  que mesmo a gente decidiu isso?". Serve para nomes de produto, de público e de
  promessa, e para registrar as decisões difíceis de desfazer. Não serve para
  criar um nome do zero, definir tom de voz nem reescrever um texto inteiro.
license: MIT
metadata:
  author: Diego Isaac
  version: 0.1.1
---

# vocabulario-da-marca

Definir, com a pessoa, um termo para cada produto, público ou promessa e registrar a decisão.

Quando a marca tem três nomes para a mesma oferta, cada pessoa e cada IA escolhe
um. O cliente lê três nomes e entende três ofertas. A página de vocabulário
resolve a escolha uma única vez.

O modelo traz as confusões que encontrou e recomenda uma saída. A pessoa decide,
porque só ela conhece a operação.

## Lê antes

1. `referencias/pagina.md`: a forma da página e as regras de cada termo.
2. O que a pessoa colou ou já tem: site, posts, propostas, mensagens de clientes e um vocabulário anterior, se houver.

Se a pessoa só quer escrever usando um vocabulário pronto, ler a página e
escrever. Esta skill é para criar ou mudar o vocabulário.

## O caminho

### 1. Juntar as palavras

Pedir de dois a quatro textos de lugares diferentes, com uma mensagem de cliente
entre eles. Misturar lugares ajuda, porque é entre um e outro que o nome muda.
Sem texto nenhum, começar com uma pergunta: "como você explica o que vende para
quem nunca ouviu falar?"

### 2. Achar as confusões

Procurar quatro casos, sempre com o trecho e o lugar de onde saiu:

- **Vários nomes, uma coisa.** "Plano", "assinatura" e "clube" para a mesma compra.
- **Um nome, várias coisas.** "Programa" é o curso, o desconto e o podcast.
- **A marca diz de um jeito, o cliente de outro.** O site diz "avaliação corporal", o cliente pergunta pela "aula teste".
- **Promessa sem medida.** "Personalizado" pode ser uma cor à escolha ou um projeto feito do zero.

Mostrar a lista curta, com a confusão que mais atrapalha a venda em primeiro
lugar. Se não houver confusão, dizer isso e parar.

### 3. Resolver uma por vez

Para cada confusão, na mesma mensagem:

1. O que apareceu, com os trechos.
2. A recomendação e o motivo, em uma frase.
3. Uma cena que force a diferença a aparecer, terminada em uma pergunta.

A cena é o teste. "Plano e pacote são a mesma coisa?" costuma receber um sim
rápido. "Quem compra oito aulas e falta duas perde as aulas?" mostra se são uma
coisa ou duas. Usar casos de borda: quem cancela, quem falta, quem compra pela
segunda vez, quem compra para outra pessoa.

Se a resposta contradiz um texto que a pessoa colou, dizer na hora: "o site fala
em avaliação gratuita, e você me disse que a primeira aula é paga. Qual vale?"

Se forem duas coisas, são dois termos. Uma fusão forçada cria a próxima confusão.

### 4. Escolher a palavra

Na dúvida entre duas, vale esta ordem:

1. A que não engana sobre preço, prazo ou resultado.
2. A que o cliente já usa.
3. A que a equipe consegue dizer em voz alta sem explicar.

Uma palavra genérica recebe um complemento quando pode designar duas coisas:
"programa de indicação" em vez de "programa".

A palavra do cliente entra ao lado da palavra da marca, mesmo quando a escolha é
outra. É por ela que ele procura e pergunta. Usar só o que apareceu em mensagem,
avaliação ou na fala da pessoa, com a origem. Se ninguém sabe como o cliente
chama, escrever "ainda não sabemos".

### 5. Escrever na hora

Termo resolvido entra na página antes da próxima pergunta. Mostrar só o termo
novo, no formato de `referencias/pagina.md`, e seguir.

Onde dá para gravar, a página fica em `vocabulario.md`, ou no lugar que o projeto
já usa. Dizer o lugar uma vez, no começo. Se a pessoa não quiser arquivo, manter
tudo na conversa.

A página guarda só palavras. Preço, processo, tom de voz e plano ficam fora,
mesmo quando aparecem na conversa.

### 6. Registrar decisão, só quando merece

Oferecer o registro quando as três respostas forem sim:

1. Voltar atrás sairia caro?
2. Quem chegar depois vai estranhar?
3. Havia outra opção de verdade?

Se uma for não, seguir sem registro. A forma está em `referencias/decisoes.md`.

## Quando a página já existe

- Palavra nova que contradiz a página: apontar e perguntar qual vale. "A página diz aluno, e este texto diz paciente. Mudou ou escapou?"
- Termo que mudou: trocar a definição e passar a palavra antiga para "Evitar".
- Termo que ninguém usa mais: sugerir tirar.

A página também precisa de cortes. Acima de vinte termos, propor uma redução: sai o que
qualquer pessoa do ramo já entende.

## Fechar

Quando as confusões da lista estiverem resolvidas, ou quando a pessoa disser
"chega", entregar nesta ordem:

1. **A página inteira**, pronta para colar.
2. **O que muda agora:** os trechos colados no começo que usam uma palavra da lista "Evitar", cada um com a troca. Só a palavra muda. Quem quiser reescrever o texto pede à parte.
3. **As decisões registradas**, se houver.
4. **O que ficou em aberto**, e quem sabe a resposta.

Dizer como usar: colar a página no começo da conversa com a IA, ou guardar nas
instruções do projeto.

## Cuidados

- **Não inventar.** Nem fala de cliente, nem regra do negócio, nem motivo de decisão. O que o modelo supôs aparece como suposição.
- **Dado de cliente fica fora.** Da mensagem colada, aproveitar a palavra e deixar nome, telefone e história.
- **Termo de lei ou de contrato** fica como está. Se a palavra envolve regra de profissão, saúde ou dinheiro, avisar que alguém da área precisa confirmar.
- **Marca sem definição.** Se a pessoa ainda não sabe o que vende ou para quem, dizer isso e parar. Vocabulário não decide posicionamento.

Um caso completo: `exemplos/pilates-conversa.md` e a página que saiu dela,
`exemplos/pilates-vocabulario.md`.
