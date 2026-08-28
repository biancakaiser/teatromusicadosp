# 3. O que é um Metadado

Metadado é, literalmente, dado sobre o dado. É cada informação que descreve um item do acervo: o título, o autor, a data, a técnica, o local de origem. Se o item é uma peça teatral, os metadados são o que se pode afirmar sobre ela de maneira estruturada.

Na analogia do arquivo físico, os metadados são as linhas da etiqueta colada na pasta. A pasta é o item; a etiqueta descreve o que há dentro dela, em campos padronizados que permitem localizar e comparar.

A diferença entre um metadado e uma anotação livre está justamente na padronização. Quando a data é registrada em um metadado do tipo Data, o sistema sabe que aquilo é uma data: pode ordenar cronologicamente, filtrar por período e exibir de forma consistente. Se a mesma informação estivesse solta num texto descritivo, seria apenas uma sequência de caracteres.

## Onde os metadados são configurados

Como visto na seção anterior, metadados existem em dois níveis. Para criar ou editar um metadado de coleção, entre na coleção e acesse a seção Metadados. Para um metadado que valha para todo o acervo, use a seção Metadados a partir do Repositório.

1. Acesse a coleção (ou o repositório) e clique em Metadados.
2. A tela mostra, de um lado, os metadados já configurados e, de outro, a lista de tipos disponíveis para adicionar.
3. Escolha o tipo desejado e adicione-o à lista de metadados ativos.
4. Preencha o nome do metadado, a descrição e as opções de configuração.
5. Salve.

## Configurações comuns a todos os tipos

| Configuração | O que faz |
| --- | --- |
| Nome | Como o metadado aparece no formulário de cadastro e na página pública do item. |
| Descrição | Texto de orientação exibido para quem preenche. Útil para padronizar o cadastro entre várias pessoas. |
| Obrigatório | Impede salvar o item sem preencher este campo. |
| Único / Múltiplo | Define se o metadado aceita um valor apenas ou vários valores para o mesmo item. |
| Status | Publicado torna o metadado visível ao público; Privado o mantém restrito à equipe. |
| Ordem | Posição do campo no formulário e na exibição do item. |

{% hint style="success" %}
**Sobre o campo Descrição**

Vale investir tempo nele. Uma descrição como “Informe a data de estreia no formato dia/mês/ano; se apenas o ano for conhecido, use 01/01 do ano” evita divergências de preenchimento e poupa retrabalho de padronização mais tarde.
{% endhint %}

O Tainacan oferece diversos tipos de metadado — texto simples, texto longo, numérico, data, usuário, composto, entre outros. As três seções a seguir detalham os tipos que exigem mais atenção no dia a dia deste acervo.

## 3.1. Metadado de Relacionamento

O metadado de Relacionamento cria uma ligação entre itens de coleções diferentes. Em vez de digitar um texto, quem cadastra escolhe um item já existente em outra coleção.

É o tipo mais importante para acervos estruturados como este. Se existe uma coleção de Pessoas e uma coleção de Espetáculos, o metadado “Diretor” na coleção Espetáculos deve ser do tipo Relacionamento apontando para Pessoas. Assim, o diretor não é um nome digitado repetidamente, e sim uma referência ao registro daquela pessoa.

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

## 3.2. Metadado de Taxonomia

O metadado de Taxonomia conecta o item a uma lista de termos controlados — um vocabulário previamente definido pela instituição. Em vez de digitar livremente, quem cadastra escolhe entre os termos disponíveis.

A diferença em relação ao Relacionamento é o que está do outro lado da ligação. No Relacionamento, o destino é um item completo de outra coleção, com sua própria ficha e seus próprios metadados. Na Taxonomia, o destino é um termo de vocabulário: mais simples, sem ficha própria de metadados, mas hierarquizável e reaproveitável em várias coleções.

| Critério | Relacionamento | Taxonomia |
| --- | --- | --- |
| O que é escolhido | Um item de outra coleção | Um termo de um vocabulário |
| O destino tem ficha própria? | Sim, com metadados completos | Não, apenas nome, descrição e imagem |
| Permite hierarquia? | Não diretamente | Sim, com termos pai e filhos |
| Uso típico | Pessoas, Companhias, Peças | Gêneros, técnicas, assuntos |

### Como configurar

1. A taxonomia precisa existir antes. Se ainda não existe, crie-a primeiro (ver seção 11).
2. Na seção Metadados da coleção, adicione um metadado do tipo Taxonomia.
3. Escolha, na lista, qual taxonomia será usada.
4. Defina se aceita múltiplos termos por item.
5. Defina se novos termos podem ser criados durante o cadastro do item. Deixar essa opção desativada é o caminho mais seguro para manter o vocabulário sob controle.
6. Escolha o formato de entrada (lista suspensa, caixas de seleção ou busca), conforme o tamanho do vocabulário.
7. Salve.

{% hint style="success" %}
**Sobre permitir a criação de termos no cadastro**

Habilitar essa opção acelera o trabalho, mas abre espaço para duplicações e variações de grafia — “Drama”, “drama” e “Dramático” convivendo no mesmo vocabulário. Em acervos com várias pessoas cadastrando, o recomendável é manter desativado e centralizar a criação de termos em quem coordena.
{% endhint %}

## 3.3. Metadado de Caixa de Seleção

O metadado de Caixa de Seleção — também chamado de Lista de Seleção — oferece um conjunto fixo e curto de opções, definidas na própria configuração do metadado. Funciona como uma taxonomia simplificada: as opções são padronizadas, mas não geram termos clicáveis nem hierarquia, e existem apenas dentro daquele metadado.

É o tipo indicado para informações internas de controle, com poucas alternativas estáveis. Exemplos: estado de conservação (Ótimo, Bom, Regular, Ruim), situação de digitalização (Pendente, Em andamento, Concluída) ou tipo de suporte quando a lista é curta e não muda.

### Como configurar

1. Na seção Metadados da coleção, adicione um metadado do tipo Caixa de Seleção (Lista de Seleção).
2. No campo de opções, cadastre uma alternativa por linha.
3. Defina se aceita múltiplas escolhas ou apenas uma.
4. Salve.

{% hint style="info" %}
**Como escolher entre os três tipos**

Use Relacionamento quando o valor for uma entidade que merece ficha própria — uma pessoa, uma companhia. Use Taxonomia quando o valor for um assunto compartilhado por várias coleções, que deve virar filtro navegável e pode ter hierarquia. Use Caixa de Seleção quando forem poucas opções fixas, de controle interno, sem necessidade de navegação pública.
{% endhint %}
