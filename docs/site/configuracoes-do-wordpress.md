# 3. Onde ficam as configurações do WordPress

As configurações gerais do site ficam no item **Configurações**, no final do menu lateral do painel. Elas definem o comportamento do site como um todo: nome, endereço, idioma, qual página abre primeiro, como os endereços das páginas são formados, entre outros.

Essas opções raramente precisam ser alteradas no dia a dia. Ainda assim, vale saber onde estão e o que fazem, para entender por que o site se comporta de determinada maneira.

{% hint style="warning" %}
**Atenção**

As configurações afetam o site inteiro, e algumas delas podem até tirar o site do ar. Consulte a equipe técnica antes de alterar qualquer opção desta área.
{% endhint %}

## As telas do menu Configurações

| Tela              | O que controla                                                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Geral             | Título e descrição do site, endereço do WordPress e do site, e-mail de administração, idioma, fuso horário e formato de data.                 |
| Escrita           | Categoria padrão dos posts e formato padrão de publicação.                                                                                    |
| Leitura           | O que aparece na página inicial (uma página fixa ou a lista de posts), quantos posts por página e se o site pode ser indexado por buscadores. |
| Discussão         | Comentários: se são permitidos, se precisam de aprovação e como são moderados.                                                                |
| Mídia             | Os tamanhos em que o WordPress recorta automaticamente as imagens enviadas.                                                                   |
| Links permanentes | O formato dos endereços das páginas e posts (por exemplo, `/sobre/` ou `/2026/08/nome-do-post/`).                                             |
| Privacidade       | Qual página do site é a Política de Privacidade.                                                                                              |

Plugins também podem acrescentar telas a esse menu. Quando um plugin novo é instalado, é comum que suas opções apareçam aqui, como um subitem de Configurações.

## As opções que mais importam

**Leitura > Sua página inicial exibe.** Define se quem chega ao site vê uma página fixa (a página inicial do projeto) ou a lista dos posts mais recentes. Também define qual página funciona como “página de posts”, onde as notícias são listadas. Trocar essa opção muda imediatamente a página de entrada do site.

**Leitura > Visibilidade nos mecanismos de busca.** Enquanto o site está em desenvolvimento, essa caixa costuma ficar marcada para pedir aos buscadores que não indexem o site. Ela precisa ser desmarcada quando o site for ao ar no domínio de produção.

**Links permanentes.** Alterar o formato depois que o site está no ar muda os endereços de todas as páginas e posts, e pode quebrar links já divulgados. Mexa apenas com orientação técnica.

{% hint style="danger" %}
**Nunca altere os endereços em Geral**

Os campos “Endereço do WordPress (URL)” e “Endereço do site (URL)” definem onde o site está hospedado. Um erro de digitação nesses campos pode deixar o painel inacessível, e a correção passa a exigir acesso direto ao servidor.
{% endhint %}

## Outras áreas de configuração do site

Além do menu Configurações, há outras áreas do painel que mudam o comportamento do site:

| Menu        | O que contém                                                                                              | Saiba mais                                                                                        |
| ----------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Blocksy     | Painel do tema Blocksy e suas extensões (criado pelo plugin Blocksy Companion).                           | [Operações › 10. Como configurar o tema](../operacoes-do-dia-a-dia/10-configurar-tema.md)         |
| Stackable   | Painel do plugin Stackable, que acrescenta blocos extras ao editor de páginas e posts. Em **Stackable > Configurações** escolhe-se quais blocos ficam disponíveis no editor. | [Conceitos básicos › 9. O que é um Plugin](../conceitos-basicos/09-plugin.md)                     |
| Espetáculos | Configurações customizadas para o funcionamento da tabela de listagem de espetáculos                      | [5. Onde ficam as configurações de Espetáculos](05-configuracoes-espetaculos.md)                  |
| Tainacan    | As configurações do acervo, que são independentes das configurações do WordPress.                         | [4. Onde ficam as coleções, itens e demais configurações do Tainacan](04-onde-fica-o-tainacan.md) |
| Aparência   | Tema, Personalizador, menus, widgets e padrões de bloco.                                                  | [Conceitos básicos › 8. O que é um Tema](../conceitos-basicos/08-tema.md)                         |
| Plugins     | Os plugins instalados, suas atualizações e o acesso às suas configurações.                                | [Conceitos básicos › 9. O que é um Plugin](../conceitos-basicos/09-plugin.md)                     |
| Usuários    | As pessoas com acesso ao painel e o que cada uma pode fazer (funções: Administrador, Editor, Autor etc.). | —                                                                                                 |
| Ferramentas | Importação e exportação de conteúdo do WordPress, e a tela Saúde do site, que aponta problemas técnicos.  | —                                                                                                 |

{% hint style="info" %}
**Configurações do WordPress × configurações do Tainacan**

O item Configurações do menu lateral é do WordPress e vale para o site. O Tainacan tem a sua própria área de configurações, dentro do menu Tainacan, que vale apenas para o acervo. Uma não substitui a outra.
{% endhint %}
