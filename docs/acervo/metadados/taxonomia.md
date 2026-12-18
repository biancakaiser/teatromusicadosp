# Metadado de Taxonomia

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

## Como configurar

1. A taxonomia precisa existir antes. Se ainda não existe, crie-a primeiro (ver [Como criar uma taxonomia](../taxonomias/criar-taxonomia.md)).
2. Na seção Metadados da coleção, adicione um metadado do tipo Taxonomia.
3. Escolha, na lista, qual taxonomia será usada.
4. Defina se aceita múltiplos termos por item.
5. Defina se novos termos podem ser criados durante o cadastro do item. Deixar essa opção desativada é o caminho mais seguro para manter o vocabulário sob controle.
6. Escolha o formato de entrada (lista suspensa, caixas de seleção ou busca), conforme o tamanho do vocabulário.
7. Salve.

## Como preencher no cadastro

No formulário do item, o campo de Taxonomia funciona como uma busca: digite as primeiras letras do nome procurado e o sistema sugere os itens correspondentes, ou selecione na lista de itens disponíveis. Selecione o item desejado. Para remover, clique no “x” ao lado do item selecionado.

<figure><img src="../../.gitbook/assets/Taxonomy.gif" alt=""><figcaption></figcaption></figure>

{% hint style="success" %}
**Sobre permitir a criação de termos no cadastro**

Habilitar essa opção acelera o trabalho, mas abre espaço para duplicações e variações de grafia — “Drama”, “drama” e “Dramático” convivendo no mesmo vocabulário. Em acervos com várias pessoas cadastrando, o recomendável é manter desativado e centralizar a criação de termos em quem coordena.
{% endhint %}
