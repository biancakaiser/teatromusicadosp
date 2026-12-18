# 8. Como criar e editar uma Página

Antes de começar, vale rever o que é uma página e quando usá-la em vez de um post ou de um item do acervo (ver [Conceitos básicos › 6. O que é uma Página](../conceitos-basicos/06-pagina.md)).

## Encontrar uma página existente

1. No menu lateral, clique em **Páginas > Todas as páginas**.
2. Use a busca no canto superior direito ou os filtros de status (Todos, Publicados, Rascunhos, Lixeira) para localizar a página.
3. Passe o mouse sobre o título para ver as ações: **Editar**, **Edição rápida**, **Lixeira** e **Ver**.

{% hint style="info" %}
**Atalho a partir do site**

Com o login ativo, ao visitar qualquer página do site aparece no topo a barra do WordPress, com o botão **Editar página**. Ele leva direto ao editor daquela página.
{% endhint %}

## Criar uma página nova

1. Clique em **Páginas > Adicionar nova página**.
2. Digite o título no campo “Adicionar título”.
3. Monte o conteúdo com blocos (ver abaixo).
4. Ajuste as opções do painel lateral (ver abaixo).
5. Clique em **Salvar rascunho** enquanto estiver trabalhando; use **Visualizar** para conferir o resultado.
6. Quando estiver pronta, clique em **Publicar** e confirme.

## Trabalhando com blocos

O editor mostra a página como ela ficará no site. Cada elemento é um bloco.

| Ação                        | Como fazer                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| Inserir um bloco            | Clique no botão **+** (no topo ou entre blocos) e escolha o tipo; ou digite `/` em uma linha vazia e o nome do bloco (ex.: `/imagem`). |
| Inserir um padrão pronto    | No botão **+**, abra a aba **Padrões** e escolha um (ver [10. Como configurar o tema](10-configurar-tema.md)). |
| Mover um bloco              | Use as setas ou a alça de arrastar na barra de ferramentas que aparece sobre o bloco selecionado.       |
| Configurar um bloco         | Selecione o bloco e use o painel à direita, aba **Bloco** (cores, tamanhos, espaçamentos, links).       |
| Duplicar ou remover         | Nos três pontos (⋮) da barra de ferramentas do bloco.                                                   |
| Ver a estrutura da página   | Ícone **Visão geral** (três linhas) no topo: mostra todos os blocos em forma de lista.                  |
| Desfazer                    | Ctrl+Z (Cmd+Z no Mac) ou a seta de desfazer no topo.                                                    |

## O painel lateral da página

No painel à direita, aba **Página**, ficam as opções da página como um todo:

| Opção                         | Para que serve                                                                                     |
| ----------------------------- | -------------------------------------------------------------------------------------------------- |
| Status e visibilidade         | Rascunho, Pendente, Publicado, Privado, Protegido por senha; agendamento de data.                  |
| Link (slug)                   | O trecho final do endereço da página, por exemplo `/equipe/`.                                      |
| Página ascendente (mãe)       | Coloca a página “dentro” de outra, formando hierarquia.                                            |
| Ordem                         | Número usado para ordenar páginas irmãs em algumas listagens.                                      |
| Modelo                        | Modelos de página oferecidos pelo tema, quando houver.                                             |
| Imagem destacada              | Imagem que representa a página em destaques e compartilhamentos.                                   |
| Revisões                      | Histórico de versões salvas (ver abaixo).                                                          |

O tema Blocksy acrescenta ao editor o seu próprio painel de opções (ícone do Blocksy no topo direito do editor). Nele é possível ajustar, só para aquela página, itens do layout como: exibir ou ocultar o título, largura do conteúdo, barra lateral, espaçamentos e transparência do cabeçalho. O que não for alterado ali segue o padrão definido no Personalizador.

{% hint style="warning" %}
**Cuidado ao alterar o link de uma página publicada**

Mudar o slug de uma página que já está no ar quebra os links que apontam para ela — inclusive os do menu e os já divulgados. Se precisar mudar, avise a equipe técnica para criar um redirecionamento.
{% endhint %}

## Desfazer alterações: Revisões

Cada vez que a página é salva, o WordPress guarda uma revisão. Para voltar a uma versão anterior:

1. No painel lateral, aba **Página**, clique em **Revisões**.
2. Use a barra deslizante para comparar as versões: à esquerda o texto antigo, à direita o novo, com as diferenças destacadas.
3. Clique em **Restaurar esta revisão** na versão desejada.

## Incluir a página no menu

Publicar uma página não a coloca no menu do site. Para isso:

1. Acesse **Aparência > Menus** (ou **Aparência > Personalizar > Menus**).
2. Selecione o menu a ser editado (por exemplo, o menu principal).
3. Na coluna **Páginas**, marque a página e clique em **Adicionar ao menu**.
4. Arraste o item para a posição desejada; arrastá-lo um pouco para a direita o transforma em subitem.
5. Clique em **Salvar menu**.

## Excluir uma página

Use **Lixeira** na lista de páginas. A página fica na Lixeira por 30 dias e pode ser restaurada nesse período; depois, é apagada definitivamente. Antes de excluir, verifique se ela está em algum menu ou se outras páginas apontam para ela.

{% hint style="success" %}
**Boas práticas**

Trabalhe em rascunho e use Visualizar antes de publicar. Prefira os padrões de bloco do projeto a montar seções do zero: o site fica mais consistente e a página, mais rápida de fazer.
{% endhint %}
