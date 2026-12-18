# 12. Como editar as categorias e tags dos posts

Categorias e tags organizam os **posts** do site (notícias, avisos, eventos). O que são e para que servem está em [Conceitos básicos › 7. O que é um Post](../conceitos-basicos/07-post.md); como criar e editar um post, em [9. Como criar e editar um Post](09-editar-post.md).

{% hint style="info" %}
**Só para posts**

Esta página trata das categorias e tags do WordPress, que valem apenas para os posts. Os termos que classificam os itens do acervo (gênero, nacionalidade, idioma etc.) são taxonomias do Tainacan e são editados em outro lugar (ver [6. Como editar um termo de Taxonomia](06-editar-termo.md)).
{% endhint %}

## Categoria ou tag?

|                       | Categoria                                                              | Tag                                                              |
| --------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Função                | As grandes seções do conteúdo, como as editorias de um jornal.         | Palavras-chave específicas, que descrevem o assunto de cada post. |
| Quantidade            | Poucas e estáveis.                                                     | Quantas forem úteis, criadas conforme a necessidade.              |
| Hierarquia            | Sim: uma categoria pode ter subcategorias.                             | Não: todas ficam no mesmo nível.                                  |
| Obrigatória no post?  | Sim. Todo post tem pelo menos uma; se nenhuma for marcada, vai para a categoria padrão. | Não.                                                |
| Exemplos              | *Notícias*, *Eventos*, *Pesquisa*                                      | *opereta*, *Teatro Santana*, *década de 1920*                    |

{% hint style="warning" %}
**A categoria padrão do site**

Ao ser instalado, o WordPress cria a categoria **Uncategorized** (“Sem categoria”), que é a categoria padrão: todo post publicado sem categoria vai para ela. Ela não pode ser excluída, mas pode — e deve — ser **renomeada** para algo útil, como *Notícias* (veja “Editar uma categoria”, abaixo). Também é possível escolher outra categoria como padrão em **Configurações > Escrita > Categoria padrão de posts**.
{% endhint %}

## Categorias

Todas as categorias ficam em **Posts > Categorias**. A tela tem duas partes: à esquerda, o formulário **Adicionar nova categoria**; à direita, a lista das categorias existentes, com o nome, a descrição, o slug e a **contagem** de posts de cada uma. Clicar no número da contagem abre a lista desses posts.

### Criar uma categoria

1. Clique em **Posts > Categorias**.
2. No formulário à esquerda, preencha:
   * **Nome** — como a categoria aparece no site.
   * **Slug** — a versão do nome usada no endereço (por exemplo, `noticias`). Pode ficar em branco: o WordPress cria a partir do nome, sem acentos e em minúsculas.
   * **Categoria ascendente** — escolha uma categoria-mãe apenas se esta for uma subcategoria. Para uma categoria principal, deixe **Nenhuma**.
   * **Descrição** — opcional. Dependendo do layout, aparece no topo da página da categoria.
3. Clique em **Adicionar nova categoria**. Ela aparece na lista à direita.

Também é possível criar uma categoria direto no editor do post, pelo link **Adicionar nova categoria**, no painel **Categorias**.

### Editar uma categoria

1. Em **Posts > Categorias**, passe o mouse sobre o nome da categoria.
2. Escolha:
   * **Edição rápida** — para trocar apenas o nome ou o slug, na própria lista. Clique em **Atualizar categoria** para salvar.
   * **Editar** — abre a tela completa, com nome, slug, categoria ascendente e descrição. Clique em **Atualizar** para salvar.

Renomear uma categoria muda o nome em todos os posts dela de uma vez; não é preciso editar post por post.

{% hint style="danger" %}
**Cuidado ao mudar o slug**

O slug forma o endereço da página da categoria (por exemplo, `/category/noticias/`). Ao mudá-lo, o endereço antigo deixa de funcionar — links em menus, em outras páginas ou em sites externos passam a dar erro. Mude o **nome** à vontade; o **slug**, só quando necessário, e revise os menus em seguida.
{% endhint %}

### Excluir uma categoria

1. Em **Posts > Categorias**, passe o mouse sobre o nome e clique em **Excluir**, confirmando em seguida.
2. Para excluir várias, marque-as na lista e use **Ações em massa > Excluir > Aplicar**.

O que acontece ao excluir:

* **Os posts não são apagados.** Eles apenas deixam de estar naquela categoria. Os que não tinham nenhuma outra passam para a categoria padrão.
* As **subcategorias** da categoria excluída sobem um nível, passando a pertencer à categoria-mãe dela.
* A página da categoria no site deixa de existir.

A categoria padrão não tem o link **Excluir**. Para removê-la, primeiro escolha outra como padrão em **Configurações > Escrita**.

## Tags

As tags ficam em **Posts > Tags**, numa tela idêntica à de categorias, com o formulário **Adicionar nova tag** (Nome, Slug, Descrição) e a lista das tags existentes. Como as tags não têm hierarquia, não há o campo de categoria ascendente.

* **Criar** — preencha o formulário e clique em **Adicionar nova tag**. Na prática, a maioria das tags é criada direto no editor do post, ao digitar uma palavra nova no campo **Tags**.
* **Editar** — passe o mouse sobre a tag e use **Edição rápida** (nome e slug) ou **Editar** (todos os campos).
* **Excluir** — **Excluir** na linha da tag, ou várias de uma vez por **Ações em massa**. A tag é retirada de todos os posts; os posts não são apagados.

## Aplicar categorias e tags aos posts

Há três caminhos, do mais detalhado ao mais rápido:

| Onde                                                   | Como                                                                                                                                                        | Quando usar                          |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| No editor do post                                      | No painel lateral, aba **Post**: marque as caixas em **Categorias** e digite as palavras em **Tags**, separadas por vírgula ou Enter. Clique em **Atualizar**. | Ao escrever ou revisar um post.      |
| Edição rápida                                          | Em **Posts > Todos os posts**, passe o mouse sobre o título e clique em **Edição rápida**. Marque as categorias e edite as tags (separadas por vírgula). Clique em **Atualizar**. | Para corrigir um post sem abri-lo.   |
| Edição em massa                                        | Em **Posts > Todos os posts**, marque os posts, escolha **Ações em massa > Editar** e clique em **Aplicar**. Marque as categorias e digite as tags a acrescentar. Clique em **Atualizar**. | Para acrescentar a mesma categoria ou tag a vários posts. |

A edição em massa **acrescenta** categorias e tags aos posts selecionados, sem tirar as que eles já têm. Para retirar uma categoria ou tag de um post, use a Edição rápida ou o editor do post.

{% hint style="success" %}
**Como juntar duas categorias**

O WordPress não tem um botão para fundir categorias, mas o resultado se obtém em três passos:

1. Em **Posts > Todos os posts**, escolha a categoria antiga no filtro **Todas as categorias** e clique em **Filtrar**.
2. Marque todos os posts da lista, use **Ações em massa > Editar**, marque a categoria nova e clique em **Atualizar**.
3. Em **Posts > Categorias**, exclua a categoria antiga.

Os posts ficam só na categoria nova. Lembre de atualizar os menus que apontavam para a antiga.
{% endhint %}

## Onde categorias e tags aparecem no site

* **Na página de cada categoria e tag.** O WordPress cria automaticamente uma página com todos os posts de cada categoria (`/category/slug/`) e de cada tag (`/tag/slug/`). O link **Ver**, na linha da categoria ou da tag, abre essa página.
* **Nos menus.** Uma categoria pode virar item de menu em **Aparência > Menus**, na caixa **Categorias**. Se a caixa **Tags** não aparecer, ative-a em **Opções de tela**, no topo da tela.
* **Nos cartões e nas páginas dos posts**, conforme o layout definido no tema (ver [10. Como configurar o tema](10-configurar-tema.md)).

{% hint style="success" %}
**Boas práticas**

* Antes de criar uma categoria ou tag, procure na lista se já existe uma parecida — “Evento” e “Eventos” viram duas tags diferentes.
* Mantenha um padrão de escrita: tudo no plural ou tudo no singular, com ou sem inicial maiúscula.
* Não repita como tag o nome de uma categoria.
* Revise de tempos em tempos as tags com contagem **0** ou **1**: muitas vezes são erros de digitação ou duplicatas que podem ser excluídas.
{% endhint %}
