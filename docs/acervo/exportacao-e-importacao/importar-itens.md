# Como importar itens para uma coleção

A importação cria ou atualiza vários itens de uma vez, a partir de uma planilha em formato CSV. Cada linha da planilha é um item; cada coluna é um metadado.

Use a importação para cadastrar itens em volume ou para corrigir muitos itens já existentes. Para poucos itens, o formulário é mais simples e mais seguro (ver [Como inserir um novo item a uma coleção](../itens/inserir-item.md)).

## Antes de começar

1. **Exporte a coleção** (ver [Como exportar os itens de uma coleção](exportar-itens.md)). O arquivo serve como cópia dos dados atuais e como modelo: ele já traz as colunas com os nomes certos.
2. **Confira se os itens relacionados já existem.** Uma Montagem, por exemplo, só pode ser importada depois da Peça e da Companhia a que se refere. Siga esta ordem:
   1. Gênero, Pessoa, Companhia, Teatro e Funções
   2. Peça e Elenco
   3. Montagens
   4. Espetáculos
3. **Prepare um arquivo de teste** com 3 a 5 linhas. Só importe o arquivo completo depois de conferir o resultado do teste.

{% hint style="danger" %}
**A importação não tem botão de desfazer**

Itens criados por engano precisam ser excluídos, e valores substituídos só voltam a partir da cópia exportada. Guarde essa cópia até terminar a conferência.
{% endhint %}

## Montar a planilha

* A primeira linha traz os nomes das colunas. Cada linha seguinte é um item.
* Salve em **CSV**, com codificação **UTF-8** e **vírgula** entre as colunas. O Excel em português costuma usar ponto e vírgula: nesse caso, informe esse caractere na tela de importação.
* Quando o campo aceita mais de um valor, separe os valores com `||`, sem espaços. Exemplo: `17131||16948`.
* Todas as linhas precisam ter o mesmo número de colunas do cabeçalho.

### Colunas especiais

Além dos metadados, a planilha pode ter colunas que controlam o próprio item. Os nomes devem ser escritos exatamente assim:

| Coluna                | Para que serve                                           | Valores                                                                  |
| --------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------ |
| `special_item_id`     | Identifica um item que já existe, para atualizá-lo.      | O número do item no Tainacan. Em itens novos, deixe vazio.               |
| `special_item_status` | Define o status do item.                                 | `publish` (publicado), `draft` (rascunho), `private` (privado) ou `pending` (pendente) |
| `special_document`    | Define o documento do item.                              | `file:` seguido do endereço do arquivo, `url:` seguido do endereço da página ou `text:` seguido do texto |
| `special_attachments` | Acrescenta anexos ao item.                               | Endereços dos arquivos, separados por <code>&#124;&#124;</code>          |

{% hint style="warning" %}
**Sem a coluna de status, o item vai ao ar na hora**

Se a planilha não tiver `special_item_status`, os itens novos são publicados assim que são importados. Na primeira importação, prefira `draft`, confira e só então publique.
{% endhint %}

Deixe `special_item_id` na primeira coluna e as demais colunas especiais no fim, como no arquivo exportado. Com exceção de `special_item_id`, uma coluna especial na primeira posição é ignorada.

## Regras deste acervo

### Slug ID: obrigatório e sem repetição

Todo item precisa de um **Slug ID**, que não pode se repetir dentro da coleção e forma o endereço da página do item. No formulário, o número é preenchido automaticamente. **Na importação, não:** ele precisa estar na planilha.

Para itens novos, encontre o maior Slug ID da coleção no arquivo exportado e continue a partir dele: se o maior for 6107, use 6108, 6109 e assim por diante. Não altere o Slug ID de itens já publicados, porque isso muda o endereço da página.

### Relacionamentos: use o número do item, não o nome

Nos campos que apontam para outra coleção (Peça, Companhia, Teatro, Montagem, Pessoa, Gênero), informe o `special_item_id` do item relacionado. Ele está na primeira coluna do arquivo exportado daquela coleção.

{% hint style="danger" %}
**Um número errado é gravado sem aviso**

O Tainacan não verifica se o número pertence ao item certo. Confira estes pontos:

* não confunda `special_item_id` com Slug ID: são números diferentes;
* use sempre uma exportação **do mesmo site** em que vai importar. Os números do site de testes não valem no site de produção.
{% endhint %}

### Datas: ano-mês-dia

Nos campos de data de Espetáculos e de Elenco, use o formato `AAAA-MM-DD`, como em `1927-10-21`. Formatos como `21/10/1927` são recusados. O Excel costuma mudar as datas ao abrir o arquivo: formate essas colunas como texto antes de preencher.

As datas de Pessoa, Companhia e Teatro, como nascimento e fundação, são campos de texto e aceitam qualquer formato.

### Idioma, Nacionalidade e Tipo de Espetáculo: sigla e nome

Os termos dessas listas seguem o modelo `SIGLA | Nome`, como em `PT | Português` ou `BR | Brasileira`. Copie o termo exatamente como está cadastrado, com a sigla e os espaços.

| Campo                          | Se o termo não existir                                                   |
| ------------------------------ | ------------------------------------------------------------------------ |
| Idioma e Tipo de Espetáculo    | O valor é recusado, com o erro “termo não encontrado”.                   |
| Nacionalidade e Especialidade  | Um termo novo é criado, mesmo que seja só um erro de digitação.          |

### Espetáculos: o que é preciso para aparecer na Lista

Um Espetáculo só entra na [Lista de Espetáculos](../../pesquisar/lista-de-espetaculos.md) quando ele, a Montagem, a Peça, a Companhia e o Teatro estão todos publicados.

## Colunas de cada coleção

Use os nomes abaixo no cabeçalho. Os nomes do arquivo exportado, que trazem informações extras depois de uma barra (`Teatro|relationship|display_no`), também servem.

As tabelas mostram os campos que exigem formato próprio. Os demais são textos livres. O **Slug ID** é obrigatório em todas as coleções.

<details>

<summary>Espetáculos</summary>

| Coluna             | O que informar                                              | Obrigatório |
| ------------------ | ----------------------------------------------------------- | ----------- |
| Título             | Número da Montagem e Slug ID do Espetáculo: `50636 - 748962` | Não, mas siga o padrão |
| Montagem           | `special_item_id` da Montagem                               | Sim         |
| Teatro             | `special_item_id` do Teatro                                 | Não, mas sem ele o item não aparece na Lista |
| Data do Espetáculo | `AAAA-MM-DD`                                                | Não         |
| Número de Sessões  | Número inteiro                                              | Não         |

Peça, Companhia, Idioma e Tipo não entram aqui: pertencem à Montagem.

</details>

<details>

<summary>Montagens</summary>

| Coluna             | O que informar                                                    | Obrigatório |
| ------------------ | ----------------------------------------------------------------- | ----------- |
| Título             | Nome da Peça e da Companhia: `Tosca, A (tragédia) - Maria Castro` | Não, mas siga o padrão |
| Peça               | `special_item_id` da Peça                                         | Sim         |
| Companhia          | `special_item_id` da Companhia                                    | Sim         |
| Idioma             | `SIGLA \| Nome`                                                   | Não         |
| Tipo de Espetáculo | `SIGLA \| Nome`                                                   | Não         |
| Tradutores         | `special_item_id` das Pessoas; aceita vários                      | Não         |
| Adaptadores        | `special_item_id` das Pessoas; aceita vários                      | Não         |

</details>

<details>

<summary>Peça</summary>

| Coluna             | O que informar                                   | Obrigatório |
| ------------------ | ------------------------------------------------ | ----------- |
| Título             | Artigo no final: `Viúva alegre, A`               | Não, mas preencha sempre |
| Títulos Traduzidos | Texto; aceita vários                             | Não         |
| Gênero             | `special_item_id` do item na coleção Gênero      | Não         |
| Nacionalidade      | `SIGLA \| Nome`                                  | Não         |
| Autoria do Texto   | `special_item_id` das Pessoas; aceita vários     | Não         |
| Autoria da Música  | `special_item_id` das Pessoas; aceita vários     | Não         |
| Arranjadores       | `special_item_id` das Pessoas; aceita vários     | Não         |

</details>

<details>

<summary>Pessoa</summary>

| Coluna         | O que informar                                              | Obrigatório |
| -------------- | ----------------------------------------------------------- | ----------- |
| Nome Artístico | O nome, sem repetir o de outra Pessoa já cadastrada         | Sim         |
| Gênero         | `Feminino` ou `Masculino`                                   | Não         |
| Cor            | `Branca`, `Parda` ou `Negra`                                | Não         |
| Nacionalidade  | `SIGLA \| Nome`                                             | Não         |
| Especialidade  | Termo já cadastrado na taxonomia Especialidade              | Não         |
| Funções        | `special_item_id` dos itens de Funções; aceita vários       | Não         |

Em Gênero e Cor, escreva a opção exatamente como está acima: um valor diferente é gravado sem aviso.

</details>

<details>

<summary>Companhia</summary>

| Coluna         | O que informar           | Obrigatório |
| -------------- | ------------------------ | ----------- |
| Nome Principal | O nome da companhia      | Não, mas preencha sempre |
| Outros Nomes   | Texto; aceita vários     | Não         |
| Nacionalidade  | `SIGLA \| Nome`          | Não         |

</details>

<details>

<summary>Teatro</summary>

| Coluna         | O que informar           | Obrigatório |
| -------------- | ------------------------ | ----------- |
| Nome Principal | O nome do teatro         | Não, mas preencha sempre |
| Outros Nomes   | Texto; aceita vários     | Não         |

</details>

<details>

<summary>Elenco</summary>

| Coluna       | O que informar                                                               | Obrigatório |
| ------------ | ---------------------------------------------------------------------------- | ----------- |
| Título       | Número da Companhia e as duas datas: `16771 - 1912-01-01 - 1912-02-01`       | Não, mas siga o padrão |
| Companhia    | `special_item_id` da Companhia                                               | Não, mas preencha sempre |
| Data Inicial | `AAAA-MM-DD`                                                                 | Não         |
| Data Final   | `AAAA-MM-DD`                                                                 | Não         |
| Elenco       | Pares de Pessoa e Função, pelos respectivos `special_item_id`                | Não         |

O campo **Elenco** reúne dois valores por integrante. O nome da coluna precisa ser este, entre aspas:

```
"Elenco|compound(Pessoa|relationship,Função|relationship)|multiple"
```

Em cada célula, separe Pessoa e Função por vírgula e um integrante do outro por `||`, também entre aspas:

```
"19660,9649||19661,9650"
```

Todo integrante precisa dos dois números. Ao atualizar um item, o elenco da planilha **substitui** o anterior por inteiro: inclua também quem já estava cadastrado.

</details>

<details>

<summary>Gênero e Funções</summary>

Têm apenas Título, Descrição e Slug ID.

</details>

### Exemplo: três Espetáculos novos

Os números abaixo são fictícios. Substitua-os pelos do site em que vai importar.

```
special_item_id,Título,Montagem,Teatro,Data do Espetáculo,Número de Sessões,Slug ID,special_item_status
,50001 - 999901,50001,9701,1927-10-21,2,999901,draft
,50001 - 999902,50001,9701,1927-10-22,3,999902,draft
,50002 - 999903,50002,9702,1927-10-22,1,999903,draft
```

## Importar o arquivo

1. No menu lateral do WordPress, acesse **Tainacan > Importadores**.
2. Em **Importadores disponíveis**, escolha **CSV**.
3. Em **Arquivo fonte**, envie a planilha.
4. Em **Coleção Destino**, selecione a coleção.
5. Confira as opções:

   | Opção                                      | O que usar                                                                     |
   | ------------------------------------------ | ------------------------------------------------------------------------------ |
   | Delimitador CSV                            | `,` ou `;`, conforme o arquivo                                                 |
   | Delimitador de metadado multi-valorado     | <code>&#124;&#124;</code>                                                      |
   | Delimitador de texto                       | Deixe vazio: o padrão são as aspas duplas                                      |
   | Valor vazio                                | Mantenha `[empty value]`                                                       |
   | Codificação do arquivo                     | Automático                                                                     |
   | Item Repetido                              | Atualizar, para alterar os itens existentes; Ignorar, para não mexer neles     |
   | Caminho para o servidor                    | Deixe vazio, a menos que os arquivos já estejam no servidor. Nesse caso, peça o caminho à equipe técnica |

6. Clique em **Próximo**.
7. Em **Mapeamento de Metadados**, ligue cada coluna do arquivo ao metadado correspondente da coleção. As colunas especiais são reconhecidas automaticamente. O Tainacan pode trazer o mapeamento da última importação: confira todas as linhas mesmo assim.
8. Clique em **Executar**.

O Tainacan abre a lista de processos, em **Atividades**, onde é possível acompanhar o andamento. A importação continua mesmo que você saia da página.

{% hint style="warning" %}
**Não crie metadados pela importação**

Na tela de mapeamento, não use **Criar metadado** nem **Marcar todos os metadados para serem criados**. As coleções já têm a estrutura definida, e um metadado novo duplicaria um campo existente. Deixe sem correspondência as colunas que não quer importar, como `creation_date` e `public_url`, que vêm no arquivo exportado.
{% endhint %}

## Atualizar itens existentes

O processo é o mesmo, com três cuidados:

1. Mantenha a coluna `special_item_id` preenchida. É por ela que o Tainacan encontra o item. Se o número não existir na coleção, um **item novo** é criado.
2. Em **Item Repetido**, escolha **Atualizar**.
3. Deixe na planilha só as colunas que quer mudar, além de `special_item_id`.

| Na célula                  | O que acontece com o valor atual   |
| -------------------------- | ---------------------------------- |
| Um valor novo              | É substituído                      |
| Vazia                      | É mantido                          |
| `[empty value]`            | É apagado                          |

A coluna `special_item_status` é a exceção: se ela existir e a célula estiver vazia, o item vira rascunho. Se não quer mudar o status, retire a coluna.

Para anexos, `special_attachments` acrescenta os arquivos aos que já existem. A variação `special_attachments|REPLACE` apaga definitivamente os anexos atuais antes de incluir os novos.

## Conferir o resultado

1. Em **Atividades**, veja como o processo terminou. Se aparecer **Processo concluído com erros**, abra o **arquivo de registro de erros**.
2. Na coleção, abra alguns itens importados e confira os relacionamentos, as datas e os termos.
3. Filtre a listagem por **Rascunho** e procure itens incompletos.
4. Se usou `draft`, publique os itens depois da conferência.

Quando a importação afeta espetáculos, peças, companhias, teatros, montagens ou pessoas, confira também a Lista de Espetáculos:

1. No menu lateral, acesse **Espetáculos** e veja a linha **Fila / novas tentativas**. Em volumes grandes, a atualização é feita aos poucos: aguarde chegar a **0 / 0**.
2. Se algum espetáculo publicado não aparecer na Lista, clique em **Conferir agora**.
3. Depois de importações grandes, clique em **Limpar cache das consultas**.

Essa página está explicada em [Onde ficam as configurações de Espetáculos](../configuracoes-espetaculos.md).

## Erros mais comuns

| Mensagem no registro                                                         | Causa                                                      | O que fazer                                                        |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------ |
| Slug ID é exigido                                                            | O item novo veio sem Slug ID ou o número foi recusado.     | Preencha com um número ainda não usado na coleção.                 |
| Slug ID é metadado único na coleção e há outro item com este mesmo valor     | O número já pertence a outro item.                         | Se o item é novo, use outro número. Se já existe, preencha `special_item_id`. |
| Nome Artístico é metadado único na coleção e há outro item com este mesmo valor | A Pessoa já está cadastrada.                            | Atualize o registro existente em vez de criar outro.               |
| Formato de data inválido. O formato esperado é Y-m-d                         | A data não está em `AAAA-MM-DD`.                           | Corrija o formato e confira se a planilha não o alterou ao salvar. |
| termo não encontrado.                                                        | O Idioma ou o Tipo não existe com essa grafia.             | Copie o termo cadastrado, com sigla e nome.                        |
| Mismatch count headers and row columns                                       | A linha tem mais ou menos colunas que o cabeçalho.         | Procure vírgulas em textos sem aspas e confira o Delimitador CSV.  |
| Mismatch count headers childrens and row columns in compound metadata        | Falta a Pessoa ou a Função em algum integrante do Elenco.  | Complete o par `Pessoa,Função`.                                    |
| A coluna mapeada não foi encontrada no cabeçalho CSV                         | O nome da coluna mudou desde a última importação.          | Refaça a ligação na tela de mapeamento.                            |

{% hint style="warning" %}
**Antes de importar de novo, exclua os rascunhos incompletos**

Quando um item novo falha, ele pode ficar na coleção como rascunho, sem Slug ID. Importar o arquivo corrigido não aproveita esse rascunho: cria outro item. Exclua os incompletos e importe de novo **apenas as linhas que falharam**.
{% endhint %}

## Para saber mais

A [documentação oficial do Tainacan sobre importadores](https://tainacan.github.io/tainacan-wiki/#/pt-br/importers?id=importador-csv-items) traz todas as opções do importador. Se ela disser algo diferente desta página, siga esta, que considera a versão instalada no site (1.5.1) e as regras do projeto.
