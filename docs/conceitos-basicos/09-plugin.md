# 9. O que é um Plugin

Plugin é uma extensão que **acrescenta funcionalidades** ao WordPress. O WordPress, sozinho, sabe publicar páginas e posts; todo o resto — gestão de acervo, formulários de contato, cópias de segurança, otimização para buscadores — vem de plugins.

Na analogia do museu, os plugins são os serviços contratados para o prédio: o sistema de catalogação do acervo, a bilheteria, a segurança, a climatização. Cada um tem uma função específica, é instalado à parte e precisa de manutenção própria.

Neste projeto, dois plugins são estruturais:

| Plugin              | Função no projeto                                                                     |
| ------------------- | ------------------------------------------------------------------------------------- |
| Tainacan            | Todo o sistema de acervo: coleções, itens, metadados, taxonomias, filtros, importação e exportação. |
| Blocksy Companion   | Complemento do tema Blocksy, com extensões e recursos adicionais (ver [8. O que é um Tema](08-tema.md)). |

Os demais plugins instalados podem ser consultados na tela Plugins do painel.

## Onde os plugins ficam

Todos os plugins instalados aparecem em **Plugins > Plugins instalados**. A lista mostra, para cada um, o nome, uma descrição curta, a versão, o autor e os links de ação (Ativar, Desativar, Configurações, Excluir).

As **configurações** de cada plugin, porém, podem estar em lugares diferentes, conforme o plugin:

* em um **item próprio no menu lateral** (é o caso do Tainacan e do Blocksy);
* como um **subitem de outro menu**, geralmente Configurações, Ferramentas ou Aparência;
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

Desativar o Tainacan tira o acervo do ar imediatamente. Excluí-lo pode apagar a estrutura do acervo. O mesmo cuidado vale para o Blocksy Companion, do qual dependem partes do visual do site.
{% endhint %}

## Por que manter os plugins atualizados

As atualizações corrigem falhas de segurança, resolvem erros e acompanham as novas versões do WordPress. Um plugin desatualizado é a porta de entrada mais comum para ataques a sites WordPress. Por outro lado, uma atualização pode, eventualmente, mudar um comportamento ou entrar em conflito com outro plugin — por isso atualizar exige um procedimento cuidadoso (ver [Operações › 11. Como atualizar e configurar plugins](../operacoes-do-dia-a-dia/11-gerenciar-plugins.md)).

{% hint style="warning" %}
**Instalar plugins novos**

Cada plugin novo acrescenta código ao site, com impacto em desempenho, segurança e manutenção. A instalação de plugins deve ser sempre combinada com a equipe técnica.
{% endhint %}
