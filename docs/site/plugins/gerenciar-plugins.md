# 11. Como atualizar e configurar plugins

O que é um plugin e quais são estruturais para o projeto está em [Conceitos básicos › 9. O que é um Plugin](../conceitos-basicos/09-plugin.md).

{% hint style="warning" %}
**Atenção**

Atualizar, ativar ou desativar plugins afeta o site inteiro. Siga sempre o procedimento abaixo e combine com a equipe técnica, principalmente quando a atualização for do Tainacan, do Blocksy Companion ou de uma versão principal (por exemplo, de 1.x para 2.0).
{% endhint %}

## Ver os plugins instalados

1. No menu lateral, clique em **Plugins > Plugins instalados**.
2. A lista mostra todos os plugins, com nome, descrição, versão e links de ação. Os ativos aparecem com fundo destacado.
3. Use os filtros do topo (Todos, Ativos, Inativos, Atualização disponível, Atualizações automáticas desativadas) para recortar a lista.

Quando há atualizações pendentes, um número aparece ao lado de **Plugins** e de **Painel > Atualizações** no menu lateral.

## Atualizar um plugin

**Antes de atualizar**

1. Confirme com a equipe técnica que há um backup recente do site (arquivos e banco de dados).
2. Clique em **Ver detalhes da versão X** abaixo do nome do plugin e leia as notas de alteração (*changelog*), procurando avisos sobre mudanças importantes.
3. Verifique se a nova versão é compatível com a versão do WordPress instalada (a informação aparece na mesma janela de detalhes).

**Atualizar**

1. Na linha do plugin, clique em **Atualizar agora**. Aguarde a mensagem “Atualizado!”.
2. Alternativamente, em **Painel > Atualizações**, marque os plugins e clique em **Atualizar plugins**.

**Depois de atualizar**

1. Abra o site em uma janela anônima do navegador e confira a página inicial, algumas páginas, a lista de posts, uma coleção e uma ficha de item.
2. No painel, abra o Tainacan e confira se as coleções e itens carregam normalmente.
3. Se algo estiver errado, anote o que aconteceu (qual página, qual mensagem) e acione a equipe técnica.

{% hint style="success" %}
**Um de cada vez**

Atualize os plugins um por vez e confira o site entre uma atualização e outra. Se algo quebrar, você saberá exatamente qual atualização causou o problema.
{% endhint %}

{% hint style="danger" %}
**Se o site sair do ar depois de uma atualização**

Não tente reinstalar ou excluir plugins às cegas. O WordPress costuma enviar ao e-mail de administração uma mensagem com um link de “modo de recuperação”, que permite entrar no painel e desativar o plugin com problema. Acione a equipe técnica imediatamente.
{% endhint %}

## Atualizações automáticas

Na coluna **Atualizações automáticas** da lista de plugins, cada plugin pode ter as atualizações automáticas ativadas ou desativadas.

| Situação                                                              | Recomendação                                 |
| --------------------------------------------------------------------- | -------------------------------------------- |
| Plugins simples, sem dados próprios importantes                       | Atualização automática pode ficar ativada.   |
| Tainacan, Blocksy Companion e plugins dos quais o site depende        | Manter desativada e atualizar manualmente, seguindo o procedimento acima. |

A política adotada no projeto deve ser definida pela equipe técnica.

## Configurar um plugin

As configurações de cada plugin ficam em um destes lugares:

| Onde procurar                                         | Exemplo                                                     |
| ----------------------------------------------------- | ----------------------------------------------------------- |
| Item próprio no menu lateral                          | **Tainacan**, **Blocksy**, **Espetáculos** (ver [Primeiros passos › 5](../primeiros-passos/05-configuracoes-espetaculos.md)) |
| Personalizador do tema                                | **Aparência > Personalizar** (Tainacan Support for Blocksy) |
| Subitem de Configurações, Ferramentas ou Aparência    | Configurações > (nome do plugin)                            |
| Link **Configurações** na linha do plugin             | Plugins > Plugins instalados > (plugin) > Configurações     |

Para configurar:

1. Localize a tela de configurações do plugin por um dos caminhos acima.
2. Antes de alterar, anote ou fotografe a configuração atual — muitos plugins não têm opção de desfazer.
3. Altere uma opção de cada vez e clique em **Salvar alterações**.
4. Confira o efeito no site.

## Ativar, desativar e excluir

* **Desativar** desliga o plugin, mas o mantém instalado. É o primeiro passo para investigar um problema, e pode ser revertido com **Ativar**.
* **Excluir** só fica disponível para plugins inativos e remove o plugin do site. Alguns plugins apagam, junto, os dados que criaram.
* **Adicionar novo plugin** (Plugins > Adicionar novo plugin) deve ser feito somente pela equipe técnica ou com sua autorização.

{% hint style="danger" %}
**Nunca desative nem exclua**

O **Tainacan** (o acervo sai do ar e seus dados podem ser perdidos), o **Blocksy Companion** (partes do visual e das extensões do tema deixam de funcionar), o **Tainacan Support for Blocksy** (coleções e itens perdem o visual do site) e o **Customizations - Teatro Musicado SP** (saem do ar a Lista de Espetáculos, o bloco “Como citar” e a numeração automática dos itens).
{% endhint %}
