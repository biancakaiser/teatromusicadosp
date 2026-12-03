# 9. O que é um Plugin

Plugin é uma extensão que **acrescenta funcionalidades** ao WordPress. O WordPress, sozinho, sabe publicar páginas e posts; todo o resto — gestão de acervo, formulários de contato, cópias de segurança, otimização para buscadores — vem de plugins.

Na analogia do museu, os plugins são os serviços contratados para o prédio: o sistema de catalogação do acervo, a bilheteria, a segurança, a climatização. Cada um tem uma função específica, é instalado à parte e precisa de manutenção própria.

## Plugins instalados neste site

| Plugin                                 | Estado  | Função no projeto                                                                                                                                         |
| -------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tainacan                               | Ativo   | **Estrutural.** Todo o sistema de acervo: coleções, itens, metadados, taxonomias, filtros, importação e exportação.                                        |
| Blocksy Companion                      | Ativo   | **Estrutural.** Complemento do tema Blocksy, com extensões e recursos adicionais (ver [8. O que é um Tema](08-tema.md)).                                  |
| Tainacan Support for Blocksy           | Ativo   | Faz a ponte entre o Tainacan e o tema: dá às páginas de coleções e itens o visual do site. Em **Aparência > Personalizar** define, entre outras coisas, como os itens relacionados são exibidos em cada coleção e quantos aparecem. |
| Customizations - Teatro Musicado SP    | Ativo   | Plugin feito para este projeto. Cria a Lista de Espetáculos, o bloco “Como citar”, o metadado Slug/ID e ajusta a exibição dos itens relacionados (ver abaixo). |
| Stackable – Gutenberg Blocks           | Ativo   | Acrescenta blocos extras ao editor de páginas e posts (colunas, cartões, abas, ícones etc.), usados na montagem das páginas institucionais.                 |
| WordPress Importer                     | Inativo | Importa arquivos de exportação de outro site WordPress. Fica desativado e só é usado pela equipe técnica, se necessário.                                  |

A lista completa e atualizada pode ser consultada a qualquer momento em **Plugins > Plugins instalados**.

### O plugin do projeto: Customizations - Teatro Musicado SP

Diferente dos demais, que são plugins prontos e usados por milhares de sites, este foi desenvolvido especificamente para o Teatro Musicado SP e depende do Tainacan para funcionar. Em resumo, ele:

* publica a **Lista de Espetáculos**, a tabela de apresentações com filtros, montada a partir das coleções Espetáculos, Montagens, Peças, Companhias e Teatros;
* adiciona o bloco **“Como citar”** ao final da página de cada item;
* cria o metadado **Slug/ID**, que numera automaticamente os itens novos e forma o endereço de cada página de item;
* organiza a exibição dos **itens relacionados** nas páginas de Pessoa, Peça e Companhia.

Suas configurações ficam no item **Espetáculos** do menu lateral. O passo a passo está em [Primeiros passos › 5. Onde ficam as configurações de Espetáculos](../primeiros-passos/05-configuracoes-espetaculos.md).

## Onde os plugins ficam

Todos os plugins instalados aparecem em **Plugins > Plugins instalados**. A lista mostra, para cada um, o nome, uma descrição curta, a versão, o autor e os links de ação (Ativar, Desativar, Configurações, Excluir).

As **configurações** de cada plugin, porém, podem estar em lugares diferentes, conforme o plugin:

* em um **item próprio no menu lateral** (é o caso do Tainacan, do Blocksy, do Stackable e do **Espetáculos**, do plugin do projeto);
* como um **subitem de outro menu**, geralmente Configurações, Ferramentas ou Aparência (as opções do Tainacan Support for Blocksy ficam em **Aparência > Personalizar**);
* por um link **“Configurações”** na própria linha do plugin, na tela Plugins.

## Os estados de um plugin

| Estado             | O que significa                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Ativo              | Instalado e funcionando. Suas funções aparecem no site e no painel.                                               |
| Inativo            | Instalado, mas desligado. Não funciona, mas seus dados e configurações costumam ser mantidos.                     |
| Com atualização    | Há uma versão nova disponível. Aparece um aviso abaixo do nome do plugin e um número no menu Plugins.              |
| Excluído           | Removido do site. Dependendo do plugin, os dados e configurações que ele criou também podem ser apagados.          |

{% hint style="danger" %}
**Nunca exclua nem desative o Tainacan**

Desativar o Tainacan tira o acervo do ar imediatamente. Excluí-lo pode apagar a estrutura do acervo. O mesmo cuidado vale para:

* o **Blocksy Companion**, do qual dependem partes do visual do site;
* o **Tainacan Support for Blocksy**, sem o qual as páginas de coleções e itens perdem o visual do site;
* o **Customizations - Teatro Musicado SP**, sem o qual saem do ar a Lista de Espetáculos, o bloco “Como citar” e a numeração automática dos itens.
{% endhint %}

## Por que manter os plugins atualizados

As atualizações corrigem falhas de segurança, resolvem erros e acompanham as novas versões do WordPress. Um plugin desatualizado é a porta de entrada mais comum para ataques a sites WordPress. Por outro lado, uma atualização pode, eventualmente, mudar um comportamento ou entrar em conflito com outro plugin — por isso atualizar exige um procedimento cuidadoso (ver [Operações › 11. Como atualizar e configurar plugins](../operacoes-do-dia-a-dia/11-gerenciar-plugins.md)).

{% hint style="warning" %}
**Instalar plugins novos**

Cada plugin novo acrescenta código ao site, com impacto em desempenho, segurança e manutenção. A instalação de plugins deve ser sempre combinada com a equipe técnica.
{% endhint %}
