# 15. Como importar novos itens via importador CSV

O importador CSV é a ferramenta de entrada de dados em volume. Ele lê uma planilha e cria — ou atualiza — itens da coleção a partir dela. É o caminho indicado sempre que houver dezenas ou centenas de registros a cadastrar.

## Como o arquivo deve ser montado

A regra central é simples: cada linha da planilha é um item, e cada coluna é um metadado. A primeira linha é o cabeçalho, e os nomes das colunas devem corresponder aos nomes dos metadados configurados na coleção de destino.

| Requisito | Especificação |
| --- | --- |
| Codificação | UTF-8, para preservar acentuação |
| Delimitador | Vírgula ou ponto e vírgula — informado na configuração da importação |
| Primeira linha | Cabeçalho com os nomes dos metadados |
| Valores múltiplos | Separados pelo delimitador definido para múltiplos valores |
| Textos com o delimitador | Devem estar entre aspas duplas |

## Colunas especiais

Além das colunas de metadados, o importador reconhece colunas com função reservada. As mais usadas são:

| Coluna | Função |
| --- | --- |
| special_item_id | Identificador do item, usado para atualizar registros já existentes em vez de criar novos |
| special_document | Define o documento principal do item |
| special_attachments | Define os anexos do item |
| special_item_status | Define o status do item (publicado, rascunho, privado) |

A coluna special_document aceita dois prefixos, que determinam o tratamento do conteúdo:

| Prefixo | Comportamento |
| --- | --- |
| file: | Envia o arquivo indicado para a pasta do item. Garante controle de acesso em itens privados, busca no texto de PDFs e geração automática de miniatura. |
| url: | Registra apenas o endereço externo, sem trazer o arquivo para o acervo. |

## Passo a passo da importação

1. Acesse Tainacan > Importadores no menu.
2. Escolha o importador CSV.
3. Envie o arquivo CSV.
4. Configure as opções de leitura: delimitador de coluna, delimitador de múltiplos valores e codificação.
5. Selecione a coleção de destino.
6. Faça o mapeamento: associe cada coluna do arquivo ao metadado correspondente da coleção. Confira essa tela com atenção — é aqui que a maior parte dos erros de importação se origina.
7. Defina o status com que os itens serão criados. Importar como Rascunho permite revisar antes de publicar.
8. Inicie a importação e acompanhe o processamento.
9. Ao final, verifique o relatório e confira uma amostra dos itens criados.

{% hint style="warning" %}
**Teste antes de importar tudo**

Antes de processar a planilha completa, importe um arquivo reduzido — cinco a dez linhas representativas. Confira o resultado item a item. Corrigir o mapeamento em dez registros é trivial; desfazer uma importação equivocada de cinco mil não é.
{% endhint %}

| Problema frequente | Causa provável |
| --- | --- |
| Acentos exibidos como símbolos estranhos | Arquivo salvo em codificação diferente de UTF-8 |
| Colunas embaralhadas | Delimitador informado não corresponde ao usado no arquivo |
| Metadado vazio após a importação | Coluna não mapeada ou nome divergente do metadado |
| Termo de taxonomia não vinculado | Termo inexistente no vocabulário e criação de termos desabilitada |
| Relacionamento não estabelecido | Item de destino ainda não cadastrado na coleção referenciada |
| Itens duplicados em vez de atualizados | Ausência da coluna special_item_id |

{% hint style="info" %}
**Ordem de importação em acervos relacionados**

Quando as coleções se relacionam entre si, a ordem importa. Importe primeiro as coleções referenciadas (como Pessoas e Companhias) e depois as que apontam para elas (como Espetáculos). Do contrário, os relacionamentos não encontram destino e ficam vazios.
{% endhint %}
