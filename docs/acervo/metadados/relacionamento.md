# Metadado de Relacionamento

O metadado de Relacionamento cria uma ligação entre itens de coleções diferentes. Em vez de digitar um texto, quem cadastra escolhe um item já existente em outra coleção.

É o tipo mais importante para acervos estruturados como este. Se existe uma coleção de Pessoas e uma coleção de Peças, o metadado “Autor de Música” na coleção Peças deve ser do tipo Relacionamento apontando para Pessoas. Assim, o autor não é um nome digitado repetidamente, e sim uma referência ao registro daquela pessoa.

{% hint style="info" %}
**Por que isso importa**

Quando o nome é digitado como texto livre, a mesma pessoa pode aparecer grafada de cinco maneiras diferentes ao longo de mil registros, e não há como reunir tudo o que ela fez. Com Relacionamento, existe um único registro da pessoa: corrigir a grafia em um lugar corrige em todos, e a ficha dela passa a reunir automaticamente os espetáculos em que atuou.
{% endhint %}

## Como configurar

1. Na seção Metadados da coleção, adicione um metadado do tipo Relacionamento.
2. Em Coleção relacionada, escolha a coleção de destino — aquela onde estão os itens que serão referenciados.
3. Em seguida, defina qual metadado da coleção de destino será usado na busca. Normalmente é o Título, pois é por ele que quem cadastra vai procurar.
4. Defina se o campo aceita múltiplos valores. Um espetáculo pode ter vários autores, então nesse caso a resposta é sim.
5. Salve.

{% hint style="warning" %}
**Pré-requisito**

O item de destino precisa existir antes de ser relacionado. Se um diretor ainda não está cadastrado na coleção Pessoas, ele não aparecerá na busca. Por isso a ordem de cadastro importa: primeiro as coleções referenciadas, depois as que as referenciam.
{% endhint %}

## Como preencher no cadastro

No formulário do item, o campo de Relacionamento funciona como uma busca: digite as primeiras letras do nome procurado e o sistema sugere os itens correspondentes. Selecione o item desejado na lista. Para remover, clique no “x” ao lado do item selecionado.

<figure><img src="../../.gitbook/assets/Relation.gif" alt=""><figcaption></figcaption></figure>
