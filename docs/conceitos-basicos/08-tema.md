# 8. O que é um Tema

Tema é o conjunto de modelos e estilos que define **a aparência do site**: a disposição dos elementos na tela, as cores, as fontes, o cabeçalho, o rodapé, a barra lateral e a forma como as listas de conteúdo são exibidas. O tema não guarda conteúdo: textos, imagens e itens do acervo continuam os mesmos se o tema mudar; só muda a forma como são apresentados.

Na analogia do museu, o tema é a expografia: a cor das paredes, a iluminação, a sinalização, a altura das vitrines. Trocar a expografia transforma a experiência da visita, mas as peças do acervo continuam as mesmas.

O WordPress permite ter vários temas instalados, mas **apenas um fica ativo** por vez. Os temas ficam em Aparência > Temas.

{% hint style="danger" %}
**Nunca troque o tema ativo**

Ativar outro tema muda o site inteiro na hora, e boa parte das configurações visuais feitas no tema atual não é aproveitada pelo novo. Essa decisão é exclusiva da equipe técnica.
{% endhint %}

## O tema do projeto: Blocksy

O site do Teatro Musicado SP usa o tema **Blocksy**, acompanhado do plugin **Blocksy Companion**:

| Componente         | O que é                                                                                                                  | Onde aparece no painel                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| Blocksy            | O tema em si: define layouts, cabeçalho, rodapé, cores e tipografia. É configurado pelo Personalizador.                  | Aparência > Temas e Aparência > Personalizar |
| Blocksy Companion  | Um plugin que complementa o tema com extensões opcionais (por exemplo, widgets extras, cookies, barra de leitura) e recursos de importação. | Menu Blocksy, no menu lateral; Plugins |

O Blocksy é compatível com o Tainacan: as listas de coleções e as fichas de itens do acervo também recebem o visual configurado no tema.

## Personalizador

A maior parte das configurações do Blocksy é feita no **Personalizador** (Aparência > Personalizar). É uma tela dividida em duas partes: à esquerda, os painéis de opções; à direita, uma pré-visualização do site que reflete cada alteração na hora. Nada vai para o ar até que se clique em **Publicar**.

## Layouts

No Blocksy, “layout” é a forma como o conteúdo se distribui na tela. As principais escolhas de layout são:

| Opção de layout          | O que define                                                                                          |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| Largura máxima do site   | Até onde o conteúdo se estende em telas grandes.                                                      |
| Largura do conteúdo      | Se o conteúdo ocupa a largura normal, uma largura estreita (boa para leitura) ou a tela inteira.      |
| Barra lateral (sidebar)  | Se há uma coluna lateral, à esquerda ou à direita, ou nenhuma.                                        |
| Layout de listas         | Como os posts aparecem nas listagens: em grade, em lista, simples ou com cartões, e quantas colunas.  |
| Layout de página/post    | Como o título, a imagem destacada e o conteúdo se organizam no topo de uma página ou de um post.      |
| Cabeçalho e rodapé       | Quais elementos aparecem (logo, menu, busca, redes sociais) e em que posição.                         |

Esses layouts são definidos de forma geral no Personalizador, para cada tipo de conteúdo (páginas, posts, listas), e podem ser ajustados individualmente em cada página ou post, pelo painel do Blocksy no editor.

## Blocos e padrões de bloco

O conteúdo das páginas e dos posts é montado no **editor de blocos** do WordPress. Cada elemento — parágrafo, título, imagem, botão, colunas, galeria — é um **bloco**.

Um **padrão de bloco** é um conjunto de blocos já arrumado e estilizado, pronto para ser inserido de uma vez: uma faixa de destaque com imagem e botão, um bloco de chamada para uma coleção, uma grade de cartões. Padrões garantem que as seções repetidas do site tenham sempre a mesma aparência.

| Tipo de padrão           | Comportamento                                                                                                         | Quando usar                                            |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Não sincronizado         | Ao ser inserido, vira uma cópia independente. Alterar a cópia não afeta o padrão, nem as outras cópias.               | Modelos de seção que serão adaptados em cada página    |
| Sincronizado             | Todas as inserções são o mesmo conteúdo. Alterar em um lugar altera em todos.                                         | Blocos idênticos em várias páginas (ex.: um aviso, um rodapé de créditos) |

{% hint style="info" %}
**Dois níveis de aparência**

O tema (Personalizador) define a moldura: cabeçalho, rodapé, larguras, cores e fontes do site inteiro. Os blocos e padrões definem o miolo de cada página. Para mudar algo que aparece em todas as páginas, o caminho é o Personalizador; para mudar a diagramação de uma página específica, o caminho é o editor de blocos.
{% endhint %}

O passo a passo para usar o Personalizador, as extensões do Blocksy e os padrões de bloco está em [Operações › 10. Como configurar o tema](../operacoes-do-dia-a-dia/10-configurar-tema.md).
