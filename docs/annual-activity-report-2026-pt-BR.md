# Teatro Musicado SP — Relatório Anual de Atividades (2026)

**Base do relatório:** atividades concluídas marcadas como `closed` no backlog do projeto disponível para este relatório, principalmente as issues #9–68.  
**Período representado:** março–setembro de 2026, conforme as datas de criação e encerramento registradas nas issues. Este é um relatório baseado no backlog, não uma auditoria técnica independente. Os prazos completos das iterações e os marcos do quadro não estavam disponíveis nos registros recuperados; portanto, as datas abaixo refletem a atividade das issues e não prazos contratados.

## Resumo executivo

Os trabalhos concluídos no ano levaram o Teatro Musicado SP da descoberta técnica e da prova de conceito em WordPress/Tainacan para uma coleção digital estruturada e sustentável. O projeto estabeleceu o modelo de dados, migrou e relacionou os registros das coleções, aprimorou a pesquisa e a apresentação e documentou necessidades operacionais e de suporte ao usuário. Uma frente paralela de manutenção solucionou o defeito de pesquisa no Espresso e os custos de infraestrutura. Mais tarde, o trabalho passou a explorar um painel público mais robusto de Espetáculos, concluindo-se em uma arquitetura baseada em dados normalizados e sincronização.

A cronograma-mestra abaixo foi reconstruído a partir das issues fechadas datadas. Trata-se de uma sequência de frentes de trabalho, não de uma afirmação de que todas as issues de um marco foram concluídas exatamente nessa ordem.

## Cronograma mestre e marcos principais

| Período (2026) | Marco / frente de trabalho | Resultado pretendido e principais conclusões |
|---|---|---|
| Março–julho | **WordPress: Redesign e Aplicabilidade** (marco #6) | Estabelecer uma direção viável de identidade visual e interação para WordPress/Tainacan. Foram concluídos a prova de conceito do tema, o guia de estilos e o conceito de identidade visual (#11, #13, #18); o conceito foi encerrado em julho. |
| Março–setembro | **WordPress: Estruturação Tainacan** (marco #2) | Modelar as principais entidades e relações do acervo, aprimorar os registros das coleções e tornar o Tainacan utilizável para pesquisa e catalogação. Os trabalhos começaram com provas de conceito de modelo de dados e migração (#9–10) e avançaram por modelagem de relações, estrutura de conteúdo, filtros e apresentação. Incluem, entre outras, as issues #17, #20–24, #26, #29–37, #43–45, #54, #56 e #58. |
| Abril–agosto | **Espresso: Atualizações e Manutenções** (marco #3) | Manter o serviço legado Espresso confiável, resolvendo problemas de pesquisa e infraestrutura. Foram encerrados o defeito do filtro por data (#16), a auditoria de custos da AWS e a migração para hospedagem de menor custo (#46, #49) e o registro de múltiplos tradutores/adaptadores (#57). |
| Julho–setembro | **WordPress: Migração e Sustentação** (marco #4) | Tornar a migração, os identificadores, a hospedagem, a garantia de qualidade e a administração contínua mais sustentáveis. O trabalho concluído envolveu validação final e interoperabilidade (#12), exportação compatível com HTML e mapeamento de relações (#33, #36), IDs estáveis e URLs descritivas (#47–50), requisitos de servidor (#51) e documentação operacional (#55, #60). |
| Julho–setembro | **WordPress: Novo dashboard de Espetáculos** (marco #5) | Definir e desenvolver uma apresentação pública pesquisável dos Espetáculos, com agrupamento, filtros e atualização confiável dos dados. Avaliação técnica e investigação de acesso aos dados (#52, #62) embasaram a atividade principal (#63) e as tarefas de tabela normalizada, agregação, filtros, sincronização e atualização automática (#64–68). Também foram concluídas listagens e classificações por companhia (#39–40) e filtros/ordenações interativos para planilha (#53). |

### Objetivos e resultados dos marcos

**1. WordPress: Redesign e Aplicabilidade (#6).** Objetivo: testar como a identidade e a navegação principais do projeto poderiam ser transferidas para o WordPress/Tainacan, preservando espaço para um redesign futuro. Os trabalhos fechados entregaram uma POC de tema, um guia de estilos e um conceito de identidade visual (#11, #13, #18). Em conjunto, essas entregas reduziram as incertezas de projeto antes das etapas mais amplas da plataforma.

**2. WordPress: Estruturação Tainacan (#2).** Objetivo: representar no Tainacan, de forma coerente, pessoas, companhias, peças, teatros, funções, apresentações e demais registros relacionados, tornando essas relações compreensíveis aos usuários. As atividades concluídas incluíram seleção da ferramenta e treinamento (#17, #20); POCs de dados e migração (#9–10); investigação e configuração de relacionamento/importação (#21, #31–32); cadastro e estrutura de relações (#34); reestruturação das fichas (#22–26, #35); vínculos automáticos e filtros de função (#23, #37, #43–44, #58); ajustes de layout e nomenclatura (#45, #54, #56); e organização do backlog (#29). A issue #30 registrou uma limitação de filtragem de metadados relacionados no Tainacan e direcionou essa necessidade para uma solução dedicada de Espetáculos.

**3. Espresso: Atualizações e Manutenções (#3).** Objetivo: preservar a operação do serviço Espresso existente, reduzindo defeitos e custos desnecessários de infraestrutura. Foram concluídos a correção da pesquisa por data (#16), a auditoria de cobranças inesperadas da AWS (#46), o planejamento e a execução da migração para um provedor de menor custo (#49) e a correção que permite múltiplos tradutores/adaptadores em uma produção (#57).

**4. WordPress: Migração e Sustentação (#4).** Objetivo: apoiar uma migração confiável e a administração de longo prazo por meio de portabilidade dos dados, identificadores rastreáveis, preparação operacional e procedimentos documentados. O backlog concluído inclui validação final de CRUD e interoperabilidade (#12); exportações compatíveis com HTML e mapeamento de relações (#33, #36); IDs das coleções, IDs sequenciais automáticos e slugs por ID (#47–50); requisitos de servidor (#51); e manual de uso e cadastro no Tainacan (#55, #60). Essas atividades protegeram referências históricas e relações de dados, além de reduzir a carga futura de suporte administrativo.

**5. WordPress: Novo dashboard de Espetáculos (#5).** Objetivo: disponibilizar uma forma pública de explorar Espetáculos sem depender das limitações nativas de filtragem por metadados relacionados e manter os resultados precisos à medida que os dados da coleção mudam. O time concluiu a avaliação técnica e a investigação de viabilidade por hooks (#52, #62), a atividade principal da base pública (#63), a tabela normalizada (#65), o agrupamento e os totais (#66), os filtros (#67) e a sincronização com atualização automática (#64, #68). Também foram entregues agrupamento por companhia (#39–40) e filtros/ordenações interativos para a planilha (#53). A abordagem prioriza consultas eficientes e atualizações confiáveis em vez de depender exclusivamente da visualização da coleção.

## Atividades épicas concluídas

O backlog registra as seguintes iniciativas de maior porte, cujos objetivos conectam os marcos acima:

- **POCs de plataforma e migração (#9–10, #11):** validar o mapeamento do modelo relacional legado para o Tainacan, preservar relações e mídias e testar uma camada compatível de apresentação em WordPress.
- **Estrutura das coleções e experiência de pesquisa (#22–26, #34–37, #43–45, #54, #56, #58):** aprimorar metadados e layouts de registros, conectar pessoas a companhias e trabalhos criativos, apresentar funções relevantes e facilitar a navegação por informações relacionadas.
- **Migração e prontidão operacional (#12, #33, #36, #47–51, #55, #60):** fornecer identificadores e URLs estáveis, exportações portáveis, mapeamento de relações, requisitos de hospedagem, validação e orientação aos usuários.
- **Dashboard de Espetáculos (#52, #62–68):** estabelecer a direção técnica e implementar a base de dados, os filtros, o agrupamento e a sincronização necessários para uma listagem pública utilizável.
- **Confiabilidade e controle de custos do Espresso (#16, #46, #49, #57):** restaurar a pesquisa por data, investigar custos, reduzir despesas de hospedagem e corrigir uma limitação no registro das produções.
- **Direção de design (#11, #13, #18):** definir e testar a linguagem visual do projeto e sua aplicação no WordPress.

## Resultado geral e observação do relatório

Ao final do período registrado, o backlog demonstra uma transição substancial da descoberta para a entrega: foi estabelecido um acervo estruturado no Tainacan e suas relações; práticas de migração e administração foram documentadas; o aplicativo legado recebeu manutenção voltada à confiabilidade e aos custos; e o dashboard de Espetáculos ganhou uma arquitetura definida e capacidades essenciais de dados. A cronograma também registra a evolução do escopo nos casos em que limitações da plataforma exigiram uma solução dedicada.

**Ressalva de situação:** neste relatório, “concluído” significa que a issue foi marcada como fechada no GitHub. Alguns textos das issues ainda apresentam critérios de aceite não marcados, e as datas de encerramento às vezes aparecem como valores relativos nos dados recuperados. Assim, este relatório resume as atividades fechadas no backlog e seus objetivos declarados; não afirma que todos os critérios de aceite foram validados de forma independente nem que os prazos planejados no quadro foram cumpridos.
