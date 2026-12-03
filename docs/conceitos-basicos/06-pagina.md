# 6. O que é uma Página

Página é o tipo de conteúdo do WordPress usado para textos **estáveis e institucionais**: a apresentação do projeto, a equipe, a metodologia, os créditos, o contato. São conteúdos que não envelhecem com o calendário e que o público acessa pelos menus do site.

Na analogia do museu, as páginas são os textos de parede fixos das salas: a placa de boas-vindas, o painel que explica a exposição, a ficha técnica na saída. Mudam pouco e são encontrados sempre no mesmo lugar.

## Como uma página funciona

* **Não tem data de publicação visível nem categoria.** Uma página não entra na lista de notícias e não é organizada por assunto; ela existe por si só.
* **Pode ter hierarquia.** Uma página pode ser “filha” de outra (por exemplo, *Equipe* dentro de *Sobre o projeto*), o que se reflete no endereço: `/sobre-o-projeto/equipe/`.
* **Chega ao público pelos menus e links.** Criar uma página não a coloca automaticamente no menu do site; é preciso incluí-la (ver [Operações › 8. Como criar e editar uma Página](../operacoes-do-dia-a-dia/08-editar-pagina.md)).
* **É montada com blocos.** O conteúdo é composto no editor de blocos do WordPress: cada parágrafo, título, imagem, botão ou coluna é um bloco, que pode ser movido e configurado individualmente.
* **Recebe a aparência do tema.** Largura, cabeçalho, rodapé e barra lateral vêm do tema Blocksy, e algumas dessas opções podem ser ajustadas página a página (ver [8. O que é um Tema](08-tema.md)).

## Status e visibilidade

| Status / visibilidade | Quem vê                                   | Quando usar                                         |
| --------------------- | ----------------------------------------- | --------------------------------------------------- |
| Rascunho              | Apenas quem edita no painel               | Texto em construção                                 |
| Pendente              | Apenas quem edita no painel               | Texto pronto, aguardando revisão de quem publica    |
| Agendado              | Ninguém, até a data marcada               | Publicação programada para um dia e hora            |
| Publicado (Público)   | Qualquer visitante                        | Texto revisado e pronto                             |
| Privado               | Apenas usuários logados com permissão     | Conteúdo interno da equipe                          |
| Protegido por senha   | Quem souber a senha                       | Conteúdo para um grupo restrito, sem criar contas   |

## Página do WordPress × item do Tainacan

As duas coisas geram uma tela pública no site, mas têm naturezas diferentes. A página é um **texto livre**, escrito e diagramado à mão. O item do Tainacan é um **registro estruturado**, descrito por metadados padronizados, que pode ser filtrado, buscado e exportado.

{% hint style="success" %}
**Regra prática**

Se o conteúdo é um texto que se lê do começo ao fim, é uma página. Se é um registro que precisa ser comparado, filtrado ou buscado junto com outros do mesmo tipo, é um item do acervo.
{% endhint %}

{% hint style="info" %}
**Páginas geradas pelo Tainacan**

As listas de coleções e as fichas de itens que o público vê não são páginas do WordPress: são geradas automaticamente pelo Tainacan e não aparecem em Páginas. Para alterar o conteúdo delas, edite o item ou a coleção no Tainacan.
{% endhint %}
