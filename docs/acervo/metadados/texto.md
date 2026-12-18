# Metadado de Texto e Texto Longo

Os metadados de **Texto Simples** e **Texto Longo** são os campos de digitação livre do Tainacan. A diferença entre eles está na extensão do conteúdo esperado: Texto Simples destina-se a informações curtas, de uma linha — um nome, um código, uma referência; Texto Longo destina-se a conteúdos extensos, com vários parágrafos — resumos, descrições analíticas, transcrições.

Ambos aceitam **tags HTML de formatação simples**, digitadas diretamente no campo junto do texto. Isso permite estruturar o conteúdo com títulos, ênfases, listas e caracteres sobrescritos, sem depender de um editor visual.

{% hint style="warning" %}
**Hiperlinks ainda não são suportados**

A tag `<a>` não é interpretada nesses campos: o link não é criado. Quando for necessário remeter a um endereço externo, escreva a URL como texto simples, ou registre a referência em um metadado próprio destinado a esse fim até que as atualizações do Tainacan habilitem essa opção.
{% endhint %}

## Títulos

```html
<h1> Essa TAG define um título de nível 1 </h1>
<h2> Essa TAG define um título de nível 2 </h2>
<h3> Essa TAG define um título de nível 3 </h3>
<h4> Essa TAG define um título de nível 4 </h4>
<h5> Essa TAG define um título de nível 5 </h5>
<h6> Essa TAG define um título de nível 6 </h6>
```

A formatação fica assim no site:

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

## Estrutura do texto

```html
<p> Essa TAG define um parágrafo </p>
<br> Essa TAG insere uma quebra de linha
<hr> Essa TAG insere uma linha horizontal
```

A formatação fica assim no site:

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

## Ênfase e estilo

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

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

## Citações

```html
<q> Essa TAG representa uma citação curta </q>
<blockquote> Essa TAG representa uma citação em bloco </blockquote>
```

A formatação fica assim no site:

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

## Código e texto pré-formatado

```html
<code> Essa TAG: { representa um trecho de código } </code>
<pre> Essa TAG representa texto pré-formatado </pre>
```

A formatação fica assim no site:

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

## Listas

```html
<ul> Essa TAG define uma lista não ordenada 
<li>Esse é o item da lista não ordenada </li>
</ul>

<ol> Essa TAG define uma lista ordenada 
<li>Esse é o item da lista ordenada </li>
</ol>
```

A formatação fica assim no site:

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Quando usar formatação**

Reserve as tags para o que a estrutura do texto realmente exige — uma lista de personagens, um termo em itálico, uma nota sobrescrita. Formatação aplicada de maneira irregular entre registros dificulta a leitura comparada e a padronização posterior do acervo.
{% endhint %}
