# 3. O que são Taxonomias

Taxonomia é um vocabulário controlado: uma lista de termos padronizados, definida pela instituição, usada para classificar os itens do acervo. A palavra vem do grego táxis (ordenação) e nomos (lei) — literalmente, a lei da ordenação.

Na analogia do arquivo, as taxonomias são as listas oficiais de assuntos afixadas na parede: em vez de cada pessoa inventar sua própria classificação ao etiquetar uma pasta, todas consultam a mesma lista.

Dois atributos distinguem a taxonomia de um campo de texto comum. O primeiro é a hierarquia: os termos podem ter termos-pai, formando estruturas como Teatro > Teatro musical > Musical infantil. O segundo é o compartilhamento: uma mesma taxonomia pode ser usada por várias coleções, o que mantém a classificação coerente em todo o acervo.

## Taxonomia e termo

Vale separar os dois conceitos, porque são gerenciados em telas diferentes. A taxonomia é a lista — “Gêneros teatrais”. O termo é cada entrada dessa lista — “Comédia”, “Tragédia”, “Drama”. Criar a taxonomia é criar a lista vazia; depois é preciso povoá-la com termos.

## Como criar uma taxonomia

1. Acesse Tainacan > Taxonomias no menu.
2. Clique em criar nova taxonomia.
3. Preencha o nome e a descrição.
4. Defina o status (Publicado, Privado ou Rascunho) e, se necessário, ajuste o slug — o endereço web do termo.
5. Defina se usuários autenticados podem inserir novos termos.
6. Salve para prosseguir à etapa de cadastro dos termos.
7. Adicione os termos, um a um, definindo hierarquia quando for o caso.

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Taxonomy2.gif" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Para usar a taxonomia é preciso um metadado**

Criar a taxonomia não a torna disponível no formulário de cadastro. É necessário, em seguida, criar na coleção um metadado do tipo Taxonomia apontando para ela (ver [4.3. Metadado de Taxonomia](04-metadado.md)). A taxonomia é o vocabulário; o metadado é o campo que o utiliza.
{% endhint %}

{% hint style="success" %}
**Importação de termos**

Vocabulários extensos não precisam ser digitados um a um. O Tainacan permite importar termos por planilha, pela área Tainacan > Importadores — o mesmo caminho usado para importar itens em massa.
{% endhint %}
