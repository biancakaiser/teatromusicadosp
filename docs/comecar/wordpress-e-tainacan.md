# 2. Qual a diferença entre WordPress e Tainacan

O site do Teatro Musicado SP é feito com duas ferramentas que trabalham juntas, e as duas aparecem no mesmo painel administrativo. Saber qual delas cuida de cada coisa evita procurar uma tela no lugar errado.

**O WordPress é o sistema que monta o site.** Ele cuida de tudo que é publicação: as páginas institucionais, as notícias (posts), os menus, a aparência visual (o tema), os usuários e os plugins.

**O Tainacan é um plugin instalado dentro do WordPress.** Ele acrescenta ao site um sistema de gestão de acervo: coleções, itens, metadados, taxonomias e filtros. Tudo que é registro do acervo — uma peça, uma pessoa, uma companhia — é tratado pelo Tainacan.

{% hint style="info" %}
**Uma analogia**

Se o site fosse um museu, o WordPress seria o prédio: a fachada, as salas, a sinalização, os textos de parede e o mural de avisos. O Tainacan seria a reserva técnica e o arquivo: o lugar onde cada peça do acervo é catalogada, descrita e guardada, e de onde ela sai para ser exibida nas salas.
{% endhint %}

## Quem cuida de quê

| Se você quer…                                                        | Quem cuida | Onde fica no painel                                            |
| -------------------------------------------------------------------- | ---------- | -------------------------------------------------------------- |
| Editar um texto institucional (Sobre, Equipe, Contato)               | WordPress  | Páginas                                                        |
| Publicar uma notícia, um aviso ou um evento                          | WordPress  | Posts                                                          |
| Mudar cores, fontes, cabeçalho, rodapé ou menus                      | WordPress  | Aparência                                                      |
| Enviar uma imagem para usar em uma página ou post                    | WordPress  | Mídia                                                          |
| Cadastrar ou corrigir uma peça, pessoa ou companhia do acervo        | Tainacan   | Tainacan > Coleções                                            |
| Criar ou ajustar um vocabulário (gêneros, idiomas, nacionalidades)   | Tainacan   | Tainacan > Taxonomias                                          |
| Exportar os dados do acervo para uma planilha                        | Tainacan   | Tainacan > Exportadores                                        |
| Atualizar o Tainacan ou outro plugin                                 | WordPress  | Plugins (ver [Operações › 11](../operacoes-do-dia-a-dia/11-gerenciar-plugins.md)) |

## Onde os dois se encontram

As duas ferramentas compartilham algumas coisas, e por isso convém conhecê-las:

* **O mesmo painel e o mesmo login.** Não há senha separada para o Tainacan: quem entra no WordPress (ver [1. Onde é o login administrativo do WordPress](01-login-administrativo.md)) acessa o Tainacan pelo menu lateral.
* **A mesma Biblioteca de Mídia.** As imagens enviadas para os itens do acervo ficam guardadas na Mídia do WordPress, ao lado das imagens usadas em páginas e posts.
* **O mesmo tema.** A aparência das páginas públicas do acervo (listas de coleções, fichas de itens) é dada pelo tema do WordPress — no caso deste projeto, o Blocksy (ver [Conceitos básicos › 8. O que é um Tema](../conceitos-basicos/08-tema.md)).

{% hint style="success" %}
**Regra prática**

Se a informação descreve **o acervo**, ela vai no Tainacan. Se a informação **apresenta o projeto** ao público — quem somos, o que há de novo, como navegar —, ela vai nas Páginas ou nos Posts do WordPress.
{% endhint %}
