# 4. O que é um Metadado

Metadado é, literalmente, dado sobre o dado. É cada informação que descreve um item do acervo: o título, o autor, a data, o idioma, o local de origem. Se o item é uma peça teatral, os metadados são o que se pode afirmar sobre ela de maneira estruturada.

Na analogia do arquivo físico, os metadados são as linhas da etiqueta colada na pasta. A pasta é o item; a etiqueta descreve o que há dentro dela, em campos padronizados que permitem localizar e comparar.

A diferença entre um metadado e uma anotação livre está justamente na padronização. Quando a data é registrada em um metadado do tipo Data, o sistema sabe que aquilo é uma data: pode ordenar cronologicamente, filtrar por período e exibir de forma consistente. Se a mesma informação estivesse solta num texto descritivo, seria apenas uma sequência de caracteres.

## Onde os metadados são configurados

Como visto em [Primeiros passos › 4. Onde ficam as coleções, itens e demais configurações do Tainacan](../primeiros-passos/04-onde-fica-o-tainacan.md), metadados existem em dois níveis. Para criar ou editar um metadado de coleção, entre na coleção e acesse a seção Metadados. Para um metadado que valha para todo o acervo, use a seção Metadados a partir do Repositório.

1. Acesse a coleção (ou o repositório) e clique em Metadados.
2. A tela mostra, de um lado, os metadados já configurados e, de outro, a lista de tipos disponíveis para adicionar.
3. Escolha o tipo desejado e adicione-o à lista de metadados ativos.
4. Preencha o nome do metadado, a descrição e as opções de configuração.
5. Salve.

<figure><img src="../.gitbook/assets/Collection02.gif" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/screencapture-wp-teatromusicadosp-com-br-wp-admin-admin-2026-08-28-10_53_10.png" alt=""><figcaption></figcaption></figure>

## Configurações comuns a todos os tipos

| Configuração     | O que faz                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Nome             | Como o metadado aparece no formulário de cadastro e na página pública do item.                        |
| Descrição        | Texto de orientação exibido para quem preenche. Útil para padronizar o cadastro entre várias pessoas. |
| Obrigatório      | Impede salvar o item sem preencher este campo.                                                        |
| Único / Múltiplo | Define se o metadado aceita um valor apenas ou vários valores para o mesmo item.                      |
| Status           | Publicado torna o metadado visível ao público; Privado o mantém restrito à equipe.                    |
| Ordem            | Posição do campo no formulário e na exibição do item.                                                 |

{% hint style="success" %}
**Sobre o campo Descrição**

Vale investir tempo nele. Uma descrição como “Informe a data de estreia no formato dia/mês/ano; se apenas o ano for conhecido, use 01/01 do ano” evita divergências de preenchimento e poupa retrabalho de padronização mais tarde.
{% endhint %}

O Tainacan oferece diversos tipos de metadado — texto simples, texto longo, numérico, data, usuário, composto, entre outros. As seções a seguir detalham os tipos que exigem mais atenção no dia a dia deste acervo.

## 4.1. Metadado de Texto e Texto Longo

Os metadados de **Texto Simples** e **Texto Longo** são os campos de digitação livre do Tainacan. A diferença entre eles está na extensão do conteúdo esperado: Texto Simples destina-se a informações curtas, de uma linha — um nome, um código, uma referência; Texto Longo destina-se a conteúdos extensos, com vários parágrafos — resumos, descrições analíticas, transcrições.

Ambos aceitam **tags HTML de formatação simples**, digitadas diretamente no campo junto do texto. Isso permite estruturar o conteúdo com títulos, ênfases, listas e caracteres sobrescritos, sem depender de um editor visual.

{% hint style="warning" %}
**Hiperlinks ainda não são suportados**

A tag `<a>` não é interpretada nesses campos: o link não é criado. Quando for necessário remeter a um endereço externo, escreva a URL como texto simples, ou registre a referência em um metadado próprio destinado a esse fim até que as atualizações do Tainacan habilitem essa opção.
{% endhint %}

#### Títulos

```html
<h1> Essa TAG define um título de nível 1 </h1>
<h2> Essa TAG define um título de nível 2 </h2>
<h3> Essa TAG define um título de nível 3 </h3>
<h4> Essa TAG define um título de nível 4 </h4>
<h5> Essa TAG define um título de nível 5 </h5>
<h6> Essa TAG define um título de nível 6 </h6>
```

A formatação fica assim no site:

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

#### Estrutura do texto

```html
<p> Essa TAG define um parágrafo </p>
<br> Essa TAG insere uma quebra de linha
<hr> Essa TAG insere uma linha horizontal
```

A formatação fica assim no site:

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

#### Ênfase e estilo

```html
<strong> Essa TAG indica forte importância, geralmente exibida em negrito </strong>
<b> Essa TAG deixa o texto em negrito </b>
<em> Essa TAG enfatiza o texto, geralmente exibido em itálico </em>
<i> Essa TAG deixa o texto em itálico </i>
<u> Essa TAG deixa o texto sublinhado </u>
<s> Essa TAG deixa o texto riscado </s>
<small> Essa TAG deixa o texto menor </small>
Essa TAG coloca o texto como <sub> subscrito </sub>
Essa TAG coloca o texto como <sup> sobrescrito </sup>
```

A formatação fica assim no site:

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

#### Citações

```html
<q> Essa TAG representa uma citação curta </q>
<blockquote> Essa TAG representa uma citação em bloco </blockquote>
```

A formatação fica assim no site:

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

#### Código e texto pré-formatado

```html
<code> Essa TAG: { representa um trecho de código } </code>
<pre> Essa TAG representa texto pré-formatado </pre>
```

A formatação fica assim no site:

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

#### Listas

```html
<ul> Essa TAG define uma lista não ordenada 
<li>Esse é o item da lista não ordenada </li>
</ul>

<ol> Essa TAG define uma lista ordenada 
<li>Esse é o item da lista ordenada </li>
</ol>
```

A formatação fica assim no site:

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Quando usar formatação**

Reserve as tags para o que a estrutura do texto realmente exige — uma lista de personagens, um termo em itálico, uma nota sobrescrita. Formatação aplicada de maneira irregular entre registros dificulta a leitura comparada e a padronização posterior do acervo.
{% endhint %}

## 4.2. Metadado de Relacionamento

O metadado de Relacionamento cria uma ligação entre itens de coleções diferentes. Em vez de digitar um texto, quem cadastra escolhe um item já existente em outra coleção.

É o tipo mais importante para acervos estruturados como este. Se existe uma coleção de Pessoas e uma coleção de Peças, o metadado “Autor de Música” na coleção Peças deve ser do tipo Relacionamento apontando para Pessoas. Assim, o autor não é um nome digitado repetidamente, e sim uma referência ao registro daquela pessoa.

{% hint style="info" %}
**Por que isso importa**

Quando o nome é digitado como texto livre, a mesma pessoa pode aparecer grafada de cinco maneiras diferentes ao longo de mil registros, e não há como reunir tudo o que ela fez. Com Relacionamento, existe um único registro da pessoa: corrigir a grafia em um lugar corrige em todos, e a ficha dela passa a reunir automaticamente os espetáculos em que atuou.
{% endhint %}

### Como configurar

1. Na seção Metadados da coleção, adicione um metadado do tipo Relacionamento.
2. Em Coleção relacionada, escolha a coleção de destino — aquela onde estão os itens que serão referenciados.
3. Em seguida, defina qual metadado da coleção de destino será usado na busca. Normalmente é o Título, pois é por ele que quem cadastra vai procurar.
4. Defina se o campo aceita múltiplos valores. Um espetáculo pode ter vários autores, então nesse caso a resposta é sim.
5. Salve.

{% hint style="warning" %}
**Pré-requisito**

O item de destino precisa existir antes de ser relacionado. Se um diretor ainda não está cadastrado na coleção Pessoas, ele não aparecerá na busca. Por isso a ordem de cadastro importa: primeiro as coleções referenciadas, depois as que as referenciam.
{% endhint %}

### Como preencher no cadastro

No formulário do item, o campo de Relacionamento funciona como uma busca: digite as primeiras letras do nome procurado e o sistema sugere os itens correspondentes. Selecione o item desejado na lista. Para remover, clique no “x” ao lado do item selecionado.

<figure><img src="../.gitbook/assets/Relation.gif" alt=""><figcaption></figcaption></figure>

## 4.3. Metadado de Taxonomia

O metadado de Taxonomia conecta o item a uma lista de termos controlados — um vocabulário previamente definido pela instituição. Em vez de digitar livremente, quem cadastra escolhe entre os termos disponíveis.

A diferença em relação ao Relacionamento é o que está do outro lado da ligação. No Relacionamento, o destino é um item completo de outra coleção, com sua própria ficha e seus próprios metadados. Na Taxonomia, o destino é um termo de vocabulário: mais simples, sem ficha própria de metadados, mas hierarquizável e reaproveitável em várias coleções.

| Critério                     | Relacionamento               | Taxonomia                            |
| ---------------------------- | ---------------------------- | ------------------------------------ |
| O que é escolhido            | Um item de outra coleção     | Um termo de um vocabulário           |
| O destino tem ficha própria? | Sim, com metadados completos | Não, apenas nome, descrição e imagem |
| Permite hierarquia?          | Não diretamente              | Sim, com termos pai e filhos         |
| Uso típico                   | Pessoas, Companhias, Peças   | Gêneros, Idiomas, Nacionalidade      |

{% hint style="warning" %}
Apenas o contexto Função em Membros de Companhia, apesar de conceitualmente ser mais próximo de uma Taxonomia, foi criado no sistema como um Relacionamento, por conta de uma limitação do sistema em criar múltiplos vínculos em um campo composto
{% endhint %}

### Como configurar

1. A taxonomia precisa existir antes. Se ainda não existe, crie-a primeiro (ver [3. O que são Taxonomias](03-taxonomias.md)).
2. Na seção Metadados da coleção, adicione um metadado do tipo Taxonomia.
3. Escolha, na lista, qual taxonomia será usada.
4. Defina se aceita múltiplos termos por item.
5. Defina se novos termos podem ser criados durante o cadastro do item. Deixar essa opção desativada é o caminho mais seguro para manter o vocabulário sob controle.
6. Escolha o formato de entrada (lista suspensa, caixas de seleção ou busca), conforme o tamanho do vocabulário.
7. Salve.

### Como preencher no cadastro

No formulário do item, o campo de Taxonomia funciona como uma busca: digite as primeiras letras do nome procurado e o sistema sugere os itens correspondentes, ou selecione na lista de itens disponíveis. Selecione o item desejado. Para remover, clique no “x” ao lado do item selecionado.

<figure><img src="../.gitbook/assets/Taxonomy.gif" alt=""><figcaption></figcaption></figure>

{% hint style="success" %}
**Sobre permitir a criação de termos no cadastro**

Habilitar essa opção acelera o trabalho, mas abre espaço para duplicações e variações de grafia — “Drama”, “drama” e “Dramático” convivendo no mesmo vocabulário. Em acervos com várias pessoas cadastrando, o recomendável é manter desativado e centralizar a criação de termos em quem coordena.
{% endhint %}

## 4.4. Metadado de Caixa de Seleção

O metadado de Caixa de Seleção — também chamado de Lista de Seleção — oferece um conjunto fixo e curto de opções, definidas na própria configuração do metadado. Funciona como uma taxonomia simplificada: as opções são padronizadas, mas não geram termos clicáveis nem hierarquia, e existem apenas dentro daquele metadado.

É o tipo indicado para informações internas de controle, com poucas alternativas estáveis. Exemplos: estado de conservação (Ótimo, Bom, Regular, Ruim), situação de digitalização (Pendente, Em andamento, Concluída) ou tipo de suporte quando a lista é curta e não muda.

### Como configurar

1. Na seção Metadados da coleção, adicione um metadado do tipo Caixa de Seleção (Lista de Seleção).
2. No campo de opções, cadastre uma alternativa por linha. (PAra incluir basta dar "enter" ou adicionar uma vírgula)
3. Defina se aceita múltiplas escolhas ou apenas uma.
4. Salve.

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Select2.gif" alt=""><figcaption></figcaption></figure>

### Como preencher no cadastro

No formulário do item, o campo de Seleção funciona como uma lista: Selecione o item desejado na lista. Para alterar, basta abrir a caixa e selecionar novamente.

<figure><img src="../.gitbook/assets/Select1.gif" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Como escolher entre os três tipos**

Use Relacionamento quando o valor for uma entidade que merece ficha própria — uma pessoa, uma companhia. Use Taxonomia quando o valor for um assunto compartilhado por várias coleções, que deve virar filtro navegável e pode ter hierarquia. Use Caixa de Seleção quando forem poucas opções fixas, de controle interno, sem necessidade de navegação pública.
{% endhint %}
