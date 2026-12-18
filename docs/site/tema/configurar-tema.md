# 10. Como configurar o tema (Blocksy, layouts e padrões)

Os conceitos de tema, Personalizador, layout e padrão de bloco estão em [Conceitos básicos › 8. O que é um Tema](../conceitos-basicos/08-tema.md). Esta seção mostra onde cada configuração fica e como alterá-la com segurança.

{% hint style="warning" %}
**Atenção**

As configurações do tema mudam a aparência do site inteiro, inclusive das páginas do acervo. Combine alterações com a equipe técnica e, antes de mudanças grandes, faça uma cópia das configurações (ver “Exportar as configurações”, ao final).
{% endhint %}

## Abrir o Personalizador

1. No menu lateral, clique em **Aparência > Personalizar**.
2. A tela se divide em dois: à esquerda, os painéis de opções do Blocksy; à direita, a pré-visualização do site.
3. Navegue na pré-visualização até a página que deseja observar — ela pode ser clicada normalmente.
4. Altere as opções desejadas. A pré-visualização mostra o resultado na hora, mas **nada vai para o ar ainda**.
5. Para aplicar, clique em **Publicar**, no topo do painel. Para descartar, feche o Personalizador (X) sem publicar.

{% hint style="info" %}
**Testar em celular e tablet**

No rodapé do painel há ícones de computador, tablet e celular. Use-os para conferir como a alteração fica em cada tamanho de tela. Muitas opções do Blocksy podem ter valores diferentes para cada dispositivo.
{% endhint %}

## Os painéis do Personalizador no Blocksy

| Painel                      | O que se configura                                                                                          |
| --------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Opções gerais               | Cores globais (paleta do site), tipografia, botões, formulários, layout geral (largura máxima, espaçamentos), barra lateral padrão e outros elementos globais. |
| Cabeçalho                   | O construtor do cabeçalho: logo, menu, busca, botões e redes sociais, organizados por arrastar e soltar em linhas e colunas. |
| Rodapé                      | O construtor do rodapé, no mesmo formato do cabeçalho: colunas, widgets, menus e texto de créditos.         |
| Blog / Posts                | Layout da lista de posts (grade, lista, cartões, número de colunas, elementos do cartão) e do post individual. |
| Páginas                     | Layout padrão das páginas: título, largura do conteúdo, barra lateral, espaçamentos.                        |
| Arquivos e busca            | Layout das listagens de categoria, tag, autor e resultados de busca.                                        |
| Identidade do site          | Logo, título, descrição e ícone do site (o “favicon” da aba do navegador).                                  |
| Menus e Widgets             | Os mesmos menus e widgets de Aparência, com pré-visualização ao vivo.                                       |

Os nomes exatos e a ordem dos painéis podem variar conforme a versão do Blocksy e as extensões ativas.

## Ajustar layouts

**Para o site inteiro (ou para um tipo de conteúdo):** use o Personalizador.

1. Em **Aparência > Personalizar**, abra o painel do tipo de conteúdo (por exemplo, **Páginas** ou **Blog / Posts**).
2. Ajuste a **estrutura** (com ou sem barra lateral, de que lado), a **largura do conteúdo** (normal, estreita ou largura total) e os **elementos** exibidos (título, imagem destacada, metadados como data e autor).
3. Para larguras e espaçamentos válidos em todo o site, use **Opções gerais > Layout**.
4. Clique em **Publicar**.

**Para uma página ou post específico:** use o painel do Blocksy dentro do editor.

1. Abra a página ou o post no editor.
2. Clique no ícone do Blocksy no canto superior direito do editor.
3. Ajuste as opções desejadas (ocultar título, barra lateral, largura do conteúdo, espaçamento vertical, cabeçalho transparente etc.).
4. Clique em **Atualizar**.

{% hint style="success" %}
**Do geral para o particular**

Resolva o máximo possível no Personalizador e use o painel do Blocksy no editor só para exceções. Quando cada página tem ajustes próprios, o site perde unidade visual e qualquer mudança futura precisa ser repetida página por página.
{% endhint %}

## Extensões do Blocksy (Blocksy Companion)

O plugin Blocksy Companion cria o item **Blocksy** no menu lateral. Na aba **Extensões**, cada recurso adicional pode ser ativado ou desativado individualmente. Ao ativar uma extensão, as opções dela costumam aparecer no Personalizador ou como novos blocos no editor.

Ative apenas extensões que tenham uso definido no projeto, e confira o site depois de ativar ou desativar qualquer uma delas.

## Padrões de bloco

### Inserir um padrão em uma página ou post

1. No editor, clique no botão **+** do topo.
2. Abra a aba **Padrões**.
3. Escolha a categoria à esquerda (os padrões criados para o projeto ficam em **Meus padrões**) e clique no padrão desejado. Ele é inserido onde o cursor estiver.
4. Substitua os textos e as imagens de exemplo pelo conteúdo real.

### Criar um padrão a partir de blocos existentes

1. Em uma página, selecione o bloco ou o grupo de blocos que deve virar padrão. (Para selecionar vários, clique no primeiro e, com Shift pressionado, no último; ou agrupe-os antes em um bloco **Grupo**.)
2. Nos três pontos (⋮) da barra de ferramentas, clique em **Criar padrão**.
3. Dê um nome descritivo (ex.: “Chamada para coleção”) e escolha uma categoria.
4. Defina se o padrão será **sincronizado** ou não (ver tabela em [O que é um Tema](../conceitos-basicos/08-tema.md)).
5. Clique em **Adicionar**.

### Gerenciar os padrões

Os padrões do projeto podem ser vistos, editados, renomeados e excluídos em **Aparência > Padrões**.

{% hint style="warning" %}
**Editar um padrão sincronizado altera todas as páginas**

Ao editar um padrão sincronizado — seja em Aparência > Padrões, seja dentro de uma página — a mudança aparece em todos os lugares onde ele foi inserido. Para alterar apenas um lugar, selecione o padrão na página e use **Desanexar** (ou “Desvincular”) nos três pontos: aquela cópia passa a ser independente.
{% endhint %}

## Exportar as configurações do tema

Antes de mudanças grandes no Personalizador, vale guardar uma cópia das configurações atuais. O Blocksy oferece essa opção no próprio Personalizador (em geral, no final da lista de painéis, em uma área de **Importar/Exportar** configurações). A exportação gera um arquivo que pode ser reimportado para restaurar a aparência anterior.

Se a opção não estiver visível, peça à equipe técnica um backup antes de começar.
