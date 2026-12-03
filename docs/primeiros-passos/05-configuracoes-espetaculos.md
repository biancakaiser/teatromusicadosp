# 5. Onde ficam as configurações de Espetáculos

Além do Tainacan, o site usa um plugin feito especialmente para o projeto: o **Customizations - Teatro Musicado SP**. Ele não aparece para o público com esse nome, mas é ele quem faz funcionar várias partes do acervo:

* a **Lista de Espetáculos**, a tabela pública de apresentações com filtros por peça, companhia, teatro, data e outros campos;
* o bloco **“Como citar”**, com a referência bibliográfica ao final da página de cada item;
* o metadado **Slug/ID**, que dá a cada item novo um número sequencial e forma o endereço da página do item;
* a forma como os **itens relacionados** aparecem nas páginas de Pessoa, Peça e Companhia (por exemplo, a ordem Elenco → Peça → Montagens na página de uma Pessoa).

A maior parte disso funciona sozinha e não tem configuração. O que pode ser ajustado fica numa página própria, chamada **Espetáculos**.

## Como chegar à página

1. No menu lateral do WordPress, clique em **Espetáculos** (ícone de banco de dados, na parte de cima do menu, depois de Comentários).
2. A página abre com o título **Espetáculos — Configurações**.

Outro caminho: em **Plugins > Plugins instalados**, clique em **Configurações** na linha do plugin **Customizations - Teatro Musicado SP**.

{% hint style="info" %}
**Quem vê esta página**

Apenas usuários com perfil de **Administrador**. Se o menu Espetáculos não aparece para você, seu perfil não tem essa permissão.
{% endhint %}

A página tem três partes, explicadas a seguir: as **funcionalidades opcionais**, o **cache das consultas** e o **estado da sincronização com o Tainacan**.

## Funcionalidades opcionais

No topo da página há dois interruptores. Para mudar, clique no interruptor e depois em **Salvar alterações**.

| Interruptor                                 | O que faz                                                                                                                         | Quando desligar                                                                                       |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Bloco "Como citar"                          | Adiciona a referência bibliográfica ao final da página de cada item.                                                              | Raramente. Desligado, o bloco some das páginas dos itens; nada é apagado.                             |
| Sincronização Automática com Tainacan       | Atualiza a Lista de Espetáculos a cada item salvo no Tainacan e confere tudo automaticamente a cada 3 dias.                       | Só durante manutenções ou falhas do Tainacan, para que a tabela não receba dados com erro.            |

{% hint style="warning" %}
**Desligou a sincronização? Lembre de religar**

Enquanto a sincronização estiver desligada, nenhuma edição feita no Tainacan chega à Lista de Espetáculos: o site continua mostrando os dados do momento em que ela foi desligada. Ao religar e salvar, uma conferência completa roda cerca de um minuto depois e traz tudo o que ficou para trás.
{% endhint %}

## Cache das consultas

Para a Lista de Espetáculos carregar rápido, o site guarda por um tempo o resultado das buscas já feitas (o “cache”). O botão **Limpar cache das consultas** apaga essas buscas guardadas, e elas são refeitas nas próximas visitas.

Use depois de **grandes alterações em massa** nos dados (por exemplo, uma importação ou a correção de muitos itens), para que a tabela e os filtros do site reflitam o conteúdo atual na hora.

{% hint style="success" %}
**Pode clicar sem medo**

Limpar o cache não apaga nenhum dado: a tabela de apresentações e os itens do Tainacan continuam intactos. Depois do clique aparece a mensagem “Cache das consultas limpo (N consulta(s) removida(s))”.
{% endhint %}

## Estado da sincronização com o Tainacan

A última parte mostra se a Lista de Espetáculos está em dia com o Tainacan.

| Linha                              | O que informa                                                                                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Fonte dos dados                    | De onde vêm os dados da tabela. O normal é **Tainacan — coleção Espetáculos**. “Dados de exemplo (CSV)” indica que a carga inicial ainda não foi feita. |
| Sincronização automática           | **Ativa** ou **Inativa**, conforme o interruptor acima.                                                               |
| Próxima conferência                | Data e hora da próxima conferência automática (a cada 3 dias). Mostra “—” quando a sincronização está desligada.      |
| Última atualização por edição      | Resumo da última vez que uma edição no Tainacan atualizou a tabela (quantos espetáculos inseridos, atualizados etc.).  |
| Fila / novas tentativas            | Espetáculos aguardando processamento / que falharam e serão tentados de novo. O normal é **0 / 0**.                   |

Abaixo da tabela fica o botão **Conferir agora**, que compara a tabela com o Tainacan e corrige as diferenças na hora. Com muitos itens, pode levar alguns segundos.

{% hint style="info" %}
**“Fazer a carga inicial a partir do Tainacan”**

Se a fonte dos dados estiver como CSV, o botão aparece com esse nome. Ele substitui os dados de exemplo pelos espetáculos publicados no Tainacan e liga a sincronização. É uma operação feita uma única vez, na implantação do site — combine com a equipe técnica antes de usar.
{% endhint %}

Por fim, **Últimas execuções** lista as 10 operações mais recentes (edições, conferências, limpezas de cache), com o resultado de cada uma. Os horários estão em **UTC**, ou seja, 3 horas à frente do horário de Brasília. Uma linha começando com **Erro:** deve ser comunicada à equipe técnica.

## Por que um espetáculo não aparece na Lista de Espetáculos?

Cada linha da Lista de Espetáculos corresponde a um item **publicado** da coleção Espetáculos. Para entrar na lista, todos os itens ligados a ele também precisam estar publicados:

* o **Espetáculo** em si;
* a **Montagem** a que ele pertence;
* a **Peça** e a **Companhia** dessa Montagem;
* o **Teatro** onde ocorreu.

Se qualquer um deles estiver como rascunho, privado ou na lixeira, a linha fica de fora — sem aviso.

{% hint style="success" %}
**Roteiro rápido**

1. Confira se o Espetáculo e todos os itens ligados a ele (Montagem, Peça, Companhia, Teatro) estão **publicados**.
2. Na página Espetáculos, confirme que a **Sincronização automática** está **Ativa**.
3. Clique em **Conferir agora**.
4. Se ainda não aparecer, clique em **Limpar cache das consultas** e recarregue a Lista de Espetáculos.
5. Persistindo o problema, acione a equipe técnica informando qual espetáculo está faltando.
{% endhint %}

Lembre também que, na Lista de Espetáculos, os resultados só aparecem **depois que o visitante escolhe os filtros e clica para buscar**. A página abrir sem tabela é o comportamento esperado.

## O que está sempre ligado

As demais funções do plugin — Slug/ID, modos de visualização dos itens relacionados, ordem dos relacionados e a própria Lista de Espetáculos — **não podem ser desligadas** pela página de configurações. Isso é proposital: desligá-las por engano quebraria páginas do acervo.

{% hint style="danger" %}
**Não desative o plugin**

Desativar o **Customizations - Teatro Musicado SP** em Plugins tira do ar a Lista de Espetáculos, o bloco “Como citar” e a numeração automática dos itens. Se o Tainacan estiver desativado, esta página continua acessível, mas apenas para leitura, com um aviso vermelho no topo.
{% endhint %}

Para saber mais sobre plugins em geral, veja [Conceitos básicos › 9. O que é um Plugin](../conceitos-basicos/09-plugin.md).
