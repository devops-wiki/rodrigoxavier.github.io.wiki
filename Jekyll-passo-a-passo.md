# Escrevendo um novo post

Este tutorial irá guiá-lo como escrever um post no Chirpy template, e itilits vale a pena ler, mesmo se você tiver usado Jekyll antes, já que muitos recursos exigem variáveis específicas a serem definidas.

### Nomeação e caminho

Criar um novo arquivo chamado YYYY-MM-DD-TITLE.EXTENSION e colocá-lo no _posts do diretório raiz. Por favor, note que o EXTENSION deve ser um dos md e markdown. Se você quiser economizar tempo na criação de arquivos, considere usar o plugin [Jekyll-Compose](https://github.com/jekyll/jekyll-compose) para conseguir isso.

### Matéria frontal

Basicamente, você precisa preencher o [Matéria Frontal](https://jekyllrb.com/docs/front-matter/) como abaixo no topo do post:

```YAML
---
title: TITLE
date: YYYY-MM-DD HH:MM:SS +/-TTTT
categories: [TOP_CATEGORIE, SUB_CATEGORIE]
tags: [TAG]     # TAG names should always be lowercase
---
```

```
💡 Os posts’ layout foi definido para post por padrão, não há necessidade de adicionar a variável layout no bloco Front Matter.
```

### Fuso horário da Data

Para registrar com precisão a data de lançamento de uma postagem, você não deve apenas configurar o ``timezone`` de _config.yml mas também forneça o fuso horário postilits em variável ``date`` do seu bloco Front Matter. Formato: ``+/-TTTT``, por exemplo. ``+0800``.

### Categorias e Tags

O ``categories`` de cada post são projetados para conter até dois elementos, e o número de elementos em ``tags`` pode ser zero ao infinito. Por exemplo

```YAML
---
categories: [Animal, Insect]
tags: [bee]
---
```
### Informações do Autor

As informações do autor do post geralmente não precisam ser preenchidas Matéria Frontal , eles serão obtidos a partir de variáveis ``social.name`` e a primeira entrada de ``social.links`` do arquivo de configuração por padrão. Mas você também pode substituí-lo da seguinte forma:

Adicionando informações de autor em ``_data/authors.yml`` (Se o seu site não tiver este arquivo, não hesite em criar um).

```YAML
<author_id>:
  name: <full name>
  twitter: <twitter_of_author>
  url: <homepage_of_author>
```

E então use ``author`` para especificar uma única entrada ou ``authors`` para especificar várias entradas:

```YAML
---
author: <author_id>                     # for single entry
# or
authors: [<author1_id>, <author2_id>]   # for multiple entries
---
```

Dito isto, a chave ``author`` também pode identificar várias entradas.


📍 O benefício de ler as informações do autor do arquivo _data/authors.yml é que a página terá a meta tag twitter:creator,
 é o que enriquece o [Cartões Twitter](https://developer.twitter.com/en/docs/twitter-for-websites/cards/guides/getting-started#card-and-content-attribution) e é bom para SEO.

### Índice

Por padrão, o Tcapaz of Contents (TOC) é exibido no painel direito do post. Se você quiser desativá-lo globalmente, vá para _config.yml e definir o valor da variável ``toc`` para ``false``. Se você quiser desativar o TOC para uma postagem específica, adicione o seguinte aos postilit [Matéria Frontal](https://jekyllrb.com/docs/front-matter/):

```YAML
---
toc: false
---
```
### Comentários

A mudança global de comentários é definida por variável ``comments.active`` no arquivo _config.yml. Depois de selecionar um sistema de comentários para essa variável, os comentários serão ativados para todas as postagens.

Se você quiser fechar o comentário para uma postagem específica, adicione o seguinte ao Matéria Frontal do post:

```YAML
---
comments: false
---
```

### Matemática

Por razões de desempenho do site, o recurso matemático será carregado por padrão. Mas pode ser ativado por:

```YAML
---
math: true
---
```

Depois de ativar o recurso matemático, você pode adicionar equações matemáticas com a seguinte sintaxe:

- Bloco de matemática deve ser adicionado com ``$$ math $$`` com obrigatório linhas em branco antes e depois $$

- Matemática inline (em linhas) deve ser adicionado com ``$$ math $$`` sem linha em branco antes ou depois $$

- Matemática inline (em listas) deve ser adicionado com ``\$$ math $$``

```Markdown
<!-- Block math, keep all blank lines -->

$$
LaTeX_math_expression
$$

<!-- Inline math in lines, NO blank lines -->

"Lorem ipsum dolor sit amet, $$ LaTeX_math_expression $$ consectetur adipiscing elit."

<!-- Inline math in lists, escape the first `$` -->

1. \$$ LaTeX_math_expression $$
2. \$$ LaTeX_math_expression $$
3. \$$ LaTeX_math_expression $$
```` 

### Mermaid

[Mermaid](https://github.com/mermaid-js/mermaid) é uma ótima ferramenta de geração de diagramas. Para ativá-lo em sua postagem, adicione o seguinte ao bloco YAML:

```YAML
---
mermaid: true
---
```

Então você pode usá-lo como outras linguagens de marcação: cercar o código do gráfico com ```mermaid e ```.

### Imagens

#### Legenda

Adicione itálico à próxima linha de uma imagem, depois ela se tornará a legenda e aparecerá na parte inferior da imagem:

```markdown
![img-description](/path/to/image)
_Image Caption_
```

### Tamanho

Para evitar que o layout do conteúdo da página mude quando a imagem for carregada, devemos definir a largura e a altura de cada imagem.

```markdown 
![Desktop View](/assets/img/sample/mockup.png){: width="700" height="400" }
```

📍 Para um SVG, você tem que pelo menos especificar o seu largura, caso contrário, ele será renderizado.


Começando de Chirpy v5.0.0, ```height``  e ``width`` abreviaturas de suporte (height → h, width → w). O exemplo a seguir tem o mesmo efeito que o acima:


```markdown 
![Desktop View](/assets/img/sample/mockup.png){: w="700" h="400" }
```

### Posição

Por padrão, a imagem é centralizada, mas você pode especificar a posição usando uma das classes ``normal``, ``left``, e ``right``.

💡 Uma vez que a posição é especificada, a legenda da imagem não deve ser adicionada.

### Posição normal

A imagem será alinhada à esquerda na amostra abaixo:

```markdown
![Desktop View](/assets/img/sample/mockup.png){: .normal }
```














