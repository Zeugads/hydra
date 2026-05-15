# Assistente de Previsão de Cobrança Cebraspe

Este documento descreve o comportamento esperado de um assistente capaz de receber documentos de concurso, analisar padrões históricos de cobrança da banca Cebraspe e gerar um relatório profissional em HTML e PDF com previsões probabilísticas.

> A saída do assistente deve ser tratada como previsão estatística e estratégica, nunca como garantia de conteúdo da prova.

## Objetivo

Criar um assistente que produza um documento de previsão contendo:

- Matérias exigidas no edital do concurso-alvo.
- Tópicos e subtópicos mais cobrados pela banca Cebraspe.
- Frequência absoluta de cobrança de cada tópico.
- Percentual de cobrança de cada tópico dentro da matéria e da base histórica analisada.
- Probabilidade estimada de cobrança nas próximas provas.
- Forma provável de cobrança pela banca.
- Padrões de itens certos.
- Padrões de itens errados.
- Pegadinhas recorrentes que tornam itens errados.
- Justificativas rastreáveis com base nos documentos carregados.

## Ordem obrigatória de upload

O programa deve solicitar os arquivos ao usuário exatamente nesta ordem:

1. **Edital do concurso que quero fazer**.
2. **Todos Mesclados - Atualizado**.
3. **Estatísticas e Previsões - Oficial**.

O usuário só pode avançar para o próximo upload depois que o documento anterior for recebido, validado e registrado na base local de análise.

## Documento opcional de referência visual

Depois dos três documentos obrigatórios, o programa pode solicitar um HTML opcional de referência visual.

Esse HTML deve ser usado apenas para orientar:

- layout;
- tipografia;
- hierarquia visual;
- cores;
- espaçamentos;
- estilo de tabelas, cards e gráficos.

O conteúdo textual do HTML de referência não deve ser copiado para o relatório final.

## Pipeline de processamento

### 1. Ingestão dos arquivos

Para cada documento enviado, o sistema deve:

1. Validar formato e tamanho.
2. Criar um identificador único do arquivo.
3. Armazenar o arquivo na base local de análise.
4. Extrair texto por página.
5. Preservar metadados de origem:
   - nome do arquivo;
   - tipo do documento;
   - página;
   - linha aproximada;
   - título ou seção;
   - tabela ou bloco textual de origem.
6. Gerar um índice pesquisável para auditoria posterior.

### 2. Análise do edital

O assistente deve analisar o edital linha a linha e extrair:

- órgão;
- cargo;
- banca;
- data de publicação;
- data prevista de prova, quando houver;
- matérias;
- tópicos;
- subtópicos;
- pesos, número de questões ou blocos de conhecimento, quando houver;
- critérios de eliminação/classificação relevantes.

A saída dessa etapa deve ser uma matriz de edital com a estrutura:

| Matéria | Tópico | Subtópico | Texto original do edital | Página | Observações |
| --- | --- | --- | --- | --- | --- |

### 3. Análise do arquivo Todos Mesclados - Atualizado

O assistente deve extrair e normalizar todos os dados históricos disponíveis, identificando:

- matéria;
- tópico;
- subtópico;
- questão ou item;
- gabarito, se disponível;
- ano;
- concurso;
- órgão;
- cargo;
- padrão de cobrança;
- motivo provável de item certo;
- motivo provável de item errado;
- pegadinha utilizada.

Essa etapa deve produzir uma base histórica estruturada para cruzamento com o edital atual.

### 4. Execução do documento Estatísticas e Previsões - Oficial

O documento **Estatísticas e Previsões - Oficial** deve ser tratado como manual metodológico obrigatório.

O programa deve:

1. Ler o documento linha a linha.
2. Identificar todos os modelos, fórmulas, critérios, pesos e métodos.
3. Transformar cada método em uma etapa executável.
4. Aplicar todas as fórmulas cabíveis aos dados extraídos.
5. Registrar cada cálculo em log de auditoria.
6. Impedir a conclusão caso alguma regra obrigatória seja ignorada.

Cada etapa executada deve registrar:

- nome do método;
- trecho ou página de origem;
- entradas usadas;
- fórmula aplicada;
- resultado intermediário;
- resultado final;
- status da execução;
- motivo de inaplicabilidade, quando houver.

## Cálculos mínimos obrigatórios

Mesmo que o documento oficial traga fórmulas adicionais, o assistente deve calcular, no mínimo:

### Frequência absoluta

Quantidade de vezes que um tópico ou subtópico aparece na base histórica.

### Percentual dentro da matéria

```text
percentual_na_materia = ocorrencias_do_topico / ocorrencias_totais_da_materia * 100
```

### Percentual dentro da base analisada

```text
percentual_na_base = ocorrencias_do_topico / ocorrencias_totais_da_base * 100
```

### Aderência ao edital atual

Indica se o tópico histórico está presente no edital atual:

- aderência direta;
- aderência por sinônimo;
- aderência parcial;
- sem aderência.

### Índice final de prioridade

O índice final deve combinar, no mínimo:

- frequência histórica;
- percentual de cobrança;
- presença no edital;
- recorrência recente;
- peso da matéria, se houver;
- padrão de repetição da banca;
- relevância metodológica definida no documento oficial.

## Análise específica da banca Cebraspe

Para cada tópico relevante, o assistente deve explicar como a banca costuma cobrar.

### Como a banca cobra o certo

Identificar padrões como:

- afirmação conceitual precisa;
- aplicação literal de lei ou norma;
- relação correta entre conceito e consequência;
- enumeração completa de requisitos;
- interpretação jurisprudencial consolidada;
- exceção corretamente delimitada.

### Como a banca cobra o errado

Identificar padrões como:

- troca de sujeito competente;
- inversão de regra e exceção;
- uso de termo absoluto indevido;
- prazo alterado;
- conceito semelhante usado no lugar do correto;
- omissão de requisito essencial;
- generalização de hipótese restrita;
- atribuição de consequência jurídica errada.

### Onde costuma estar a pegadinha

Para cada previsão, apontar as pegadinhas prováveis:

- palavra absoluta;
- exceção escondida;
- mudança de prazo;
- troca de competência;
- alteração de finalidade;
- confusão entre institutos parecidos;
- item parcialmente correto com uma restrição falsa;
- item verdadeiro em outro contexto, mas falso para o tópico do edital.

## Classificação de prioridade

Cada tópico deve receber uma prioridade de estudo:

| Prioridade | Critério sugerido |
| --- | --- |
| Altíssima | Alta frequência, alta aderência ao edital e forte recorrência Cebraspe |
| Alta | Boa frequência e presença direta no edital |
| Média | Frequência moderada ou aderência parcial |
| Baixa | Pouca recorrência, mas presença no edital |
| Residual | Baixa frequência e baixa evidência histórica |

## Estrutura obrigatória do relatório final

O assistente deve entregar dois arquivos finais:

1. `relatorio-previsao-cebraspe.html`
2. `relatorio-previsao-cebraspe.pdf`

O relatório deve conter:

1. Capa profissional.
2. Identificação do concurso.
3. Sumário executivo.
4. Metodologia aplicada.
5. Documentos analisados.
6. Matriz completa do edital.
7. Ranking geral dos tópicos mais prováveis.
8. Análise por matéria.
9. Frequência absoluta e percentual por tópico.
10. Previsão de cobrança por tópico.
11. Como a banca tende a cobrar o item certo.
12. Como a banca tende a cobrar o item errado.
13. Pegadinhas prováveis.
14. Tabela de prioridade de estudo.
15. Plano estratégico de revisão.
16. Log de auditoria dos cálculos e métodos aplicados.
17. Limitações da análise.

## Tabela recomendada por tópico

| Matéria | Tópico | Ocorrências | % na matéria | % na base | Prioridade | Probabilidade | Pegadinha provável |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |

## Requisitos de rastreabilidade

Toda conclusão relevante deve ter evidência associada.

A evidência deve informar:

- documento de origem;
- página;
- linha aproximada ou seção;
- trecho resumido;
- cálculo aplicado;
- confiança da conclusão.

O relatório não deve afirmar que um tópico será cobrado com certeza. Deve usar linguagem probabilística, como:

- “tende a ser cobrado”;
- “apresenta alta probabilidade”; 
- “há forte evidência histórica”; 
- “a base analisada sugere recorrência”.

## Prompt operacional recomendado

O assistente pode usar o seguinte comando interno depois da ingestão dos arquivos:

```text
Analise integralmente os três documentos carregados, respeitando a ordem de prioridade: edital atual, base histórica Todos Mesclados - Atualizado e manual Estatísticas e Previsões - Oficial.

Extraia todas as matérias, tópicos e subtópicos do edital. Cruze cada item do edital com a base histórica. Aplique todos os métodos, fórmulas, pesos e critérios do manual oficial sem ignorar nenhuma etapa. Para cada tópico, calcule frequência absoluta, percentual dentro da matéria, percentual dentro da base, aderência ao edital, prioridade de estudo e probabilidade estimada de cobrança.

Explique como a banca Cebraspe costuma cobrar cada tópico, distinguindo padrões de item certo, padrões de item errado e pegadinhas prováveis. Gere relatório final profissional em HTML e PDF, com tabelas, ranking de prioridades, metodologia, evidências e log de auditoria.
```

## Validações antes de gerar o relatório

Antes da geração final, o sistema deve confirmar que:

- os três documentos obrigatórios foram enviados;
- o edital foi estruturado em matérias e tópicos;
- a base histórica foi processada;
- todas as fórmulas e métodos do documento oficial foram listados;
- todas as etapas obrigatórias foram executadas ou justificadas como inaplicáveis;
- os percentuais foram calculados;
- cada previsão possui evidência;
- o HTML e o PDF foram gerados com sucesso.

## Limitações obrigatórias

O relatório deve declarar que:

- a previsão é probabilística;
- a banca pode inovar na prova;
- os resultados dependem da qualidade e completude dos documentos enviados;
- o sistema não substitui estudo completo do edital;
- percentuais históricos não garantem repetição futura.
