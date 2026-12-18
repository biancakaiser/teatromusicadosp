# Como exportar os itens de uma coleção

A exportação gera um arquivo com os dados dos itens, normalmente em formato CSV — o formato de planilha que pode ser aberto no Excel, no LibreOffice ou no Google Planilhas.

Exportar é útil em quatro situações recorrentes: gerar cópias de segurança dos dados descritivos, revisar o cadastro em planilha (onde é mais fácil identificar inconsistências em volume), preparar dados para relatórios, e realizar correções em massa — exportando, corrigindo na planilha e reimportando (ver [Como importar itens para uma coleção](importar-itens.md)).

## Passo a passo

1. Acesse Tainacan > Exportadores no menu.
2.  Escolha o exportador desejado — para uso geral, o exportador CSV.



    <figure><img src="../../.gitbook/assets/Export1.gif" alt=""><figcaption></figcaption></figure>


3. Selecione a coleção de origem.
4. Ajuste as opções disponíveis, como delimitador de coluna.
5. Inicie a exportação.
6. Acompanhe o processamento e, ao final, faça o download do arquivo gerado.

<figure><img src="../../.gitbook/assets/Export2.gif" alt=""><figcaption></figcaption></figure>

{% hint style="success" %}
**Abrindo o CSV sem corromper os dados**

Ao abrir um CSV exportado, não dê duplo clique no arquivo: use a função de importação de dados da planilha e indique explicitamente a codificação UTF-8 e o delimitador correto. Abrir sem esse cuidado costuma transformar acentos em símbolos estranhos e converter códigos numéricos em datas — problemas que passam despercebidos até a reimportação.
{% endhint %}

{% hint style="warning" %}
**O que a exportação de dados não inclui**

A exportação CSV contém os dados descritivos. Ela não é um backup do site: arquivos, imagens, configurações e estrutura não estão nela. O backup completo é responsabilidade da equipe técnica, por outros meios.
{% endhint %}
