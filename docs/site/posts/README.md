# 7. O que é um Post

Post é o tipo de conteúdo do WordPress usado para publicações **datadas**: notícias, avisos, relatos de atividades, divulgação de eventos e lançamentos. Cada post tem uma data de publicação e aparece automaticamente em listas ordenadas do mais recente para o mais antigo.

Na analogia do museu, os posts são o mural de avisos e o boletim de notícias: cada novidade é afixada com data, as mais novas ficam em cima, e as antigas continuam disponíveis no arquivo.

## Como um post funciona

* **Tem data.** A data de publicação define a posição do post nas listagens. Ela pode ser alterada ou agendada para o futuro.
* **Entra em listas automaticamente.** Ao ser publicado, o post passa a aparecer na página de posts do site (o “blog” ou “notícias”), nas listas da categoria a que pertence e nos feeds RSS — sem que seja preciso incluí-lo em menu algum.
* **É organizado por Categorias e Tags.** As categorias são as grandes seções (por exemplo, *Notícias*, *Eventos*, *Pesquisa*) e podem ter hierarquia; as tags são palavras-chave livres e mais específicas. Cada post tem pelo menos uma categoria (ver [Operações › 12. Como editar as categorias e tags dos posts](../operacoes-do-dia-a-dia/12-editar-categorias-e-tags.md)).
* **Tem Imagem destacada e Resumo.** A imagem destacada é a imagem que representa o post nas listagens; o resumo é o texto curto exibido junto dela. Ambos são definidos no painel lateral do editor.
* **É montado com blocos**, exatamente como as páginas.

Os status e opções de visibilidade são os mesmos das páginas (ver [6. O que é uma Página](06-pagina.md)).

## Página × Post × Item do Tainacan

| Critério                     | Página                          | Post                                   | Item do Tainacan                         |
| ---------------------------- | ------------------------------- | -------------------------------------- | ---------------------------------------- |
| Natureza                     | Texto institucional e estável   | Publicação datada                      | Registro estruturado do acervo           |
| Tem data relevante?          | Não                             | Sim, define a ordem                    | Apenas as datas descritas nos metadados  |
| Organização                  | Hierarquia (página-mãe)         | Categorias e tags                      | Coleções, metadados e taxonomias         |
| Como chega ao público        | Menus e links                   | Listas automáticas e feeds             | Listagens e filtros das coleções         |
| Exemplos                     | Sobre, Equipe, Contato          | “Nova coleção disponível”, evento      | Uma peça, uma pessoa, uma companhia      |
| Onde se edita                | Páginas                         | Posts                                  | Tainacan > Coleções                      |

{% hint style="info" %}
**Categoria do post não é taxonomia do Tainacan**

As categorias e tags dos posts são do WordPress e servem apenas para organizar as publicações. Elas não se misturam com as taxonomias do Tainacan, que classificam os itens do acervo — mesmo que, tecnicamente, ambas sejam “taxonomias”.
{% endhint %}
