# Miniguia final do tutor: base de Análise de Dados em 24 semanas

> Este miniguia é uma **saída consolidada do tutor de estudos**. Ele oferece uma
> rota inicial, mas deve ser adaptado após o diagnóstico de cada pessoa. O
> objetivo principal do projeto continua sendo auxiliar o estudo de forma
> interativa, não impor um calendário único.

## Resumo executivo

O trabalho de um analista não se resume a criar gráficos. Ele começa com uma
pergunta relevante, obtém e prepara dados, aplica métodos adequados, verifica a
qualidade do resultado e comunica uma conclusão que ajude alguém a decidir.

As fontes deste caderno apontam um núcleo comum: manipulação de dados, SQL,
estatística, visualização, conhecimento de negócio, comunicação e prática em
projetos. Excel, Power BI e Python são meios para cumprir partes desse ciclo;
nenhuma ferramenta substitui o raciocínio analítico.

Este plano distribui o núcleo em 24 semanas. Ele assume uma pessoa iniciante com
8 a 10 horas disponíveis por semana. O prazo organiza prioridades, mas não
garante domínio ou contratação. Aprendizagem é demonstrada por entregas, não por
horas de vídeo assistidas.

## Como usar este miniguia com o tutor

Antes de iniciar um mês ou uma semana:

1. execute o modo `DIAGNÓSTICO` do [guia do tutor](04-guia-do-tutor.md);
2. peça ao tutor para comparar o resultado com a etapa do miniguia;
3. use `PLANEJAR` para ajustar tempo, dificuldade e entrega;
4. use `PRATICAR` e `REVISAR` durante a execução;
5. registre a evidência produzida e a lacuna que permanece;
6. avance pelo domínio demonstrado, não apenas pela passagem do calendário.

## Regras do plano

1. Mantenha no máximo dois conceitos novos em paralelo.
2. Toda semana termina com uma evidência: consulta, gráfico, nota, explicação ou
   parte do projeto.
3. Todo mês termina com um artefato publicável.
4. Antes de trocar de ferramenta, explique por que a atual não é suficiente.
5. Registre erros, decisões e limitações — eles mostram raciocínio.
6. Use IA para questionar e revisar; execute você mesmo a análise.

## Rotina semanal

| Bloco | Tempo | Atividade |
|---|---:|---|
| Conceitos | 2 h | Ler/assistir, anotar com palavras próprias e criar perguntas |
| Prática guiada | 2 h | Reproduzir exemplos sem copiar mecanicamente |
| Projeto | 2–4 h | Aplicar o tema da semana a uma pergunta de negócio |
| Revisão ativa | 1 h | Explicar sem consulta, responder quiz e corrigir lacunas |
| Documentação | 1 h | Atualizar README, decisões, evidências e próximos passos |

## Mês 1 — Fundamentos, Excel e estatística descritiva

**Objetivo do mês:** compreender o ciclo analítico e produzir uma primeira
análise de negócio em planilha.

### Semana 1 — O problema antes da ferramenta

- **Aprender:** papel do analista, stakeholders, pergunta de negócio, métrica,
  dimensão, ciclo de análise e diferença entre descrição e diagnóstico.
- **Praticar:** transformar cinco pedidos vagos (“quero entender as vendas”) em
  perguntas específicas (“qual categoria explica a queda mensal?”).
- **Entrega:** documento com contexto, decisão, pergunta principal, hipóteses,
  métricas e dados necessários.
- **Pronto quando:** outra pessoa entende qual decisão a análise deve apoiar.
- **Fontes:** S1, S2, S3 e S4.

### Semana 2 — Planilhas e qualidade de dados

- **Aprender:** tipos, datas, ausências, duplicidades, validação, filtros,
  referências, funções condicionais e de busca.
- **Praticar:** criar uma cópia bruta e uma versão tratada de uma base de vendas;
  manter um log das alterações.
- **Entrega:** planilha limpa mais checklist de qualidade.
- **Pronto quando:** contagem de linhas, chaves, tipos e valores ausentes foram
  verificados e as transformações podem ser explicadas.
- **Fontes:** S1, S2, S3 e S6.

### Semana 3 — Estatística que ajuda a decidir

- **Aprender:** média, mediana, percentis, dispersão, distribuição, proporção,
  taxa, variação percentual, correlação e o cuidado com causalidade.
- **Praticar:** comparar grupos e explicar quando a média esconde diferenças.
- **Entrega:** nota analítica com cinco métricas calculadas e interpretadas.
- **Pronto quando:** cada número tem definição, unidade, período e interpretação.
- **Fontes:** S1, S3, S4 e S5.

### Semana 4 — Projeto 1: desempenho comercial em Excel

- **Pergunta sugerida:** quais categorias, regiões ou períodos mais contribuíram
  para a variação de receita?
- **Construir:** base tratada, indicadores, tabela dinâmica, três gráficos e uma
  página de conclusões.
- **Publicar:** arquivo da planilha, imagem do painel, dicionário de dados e
  README curto.
- **Pronto quando:** há pelo menos um achado, uma limitação e uma ação sugerida.

## Mês 2 — SQL e pensamento relacional

**Objetivo do mês:** responder perguntas de negócio consultando dados
relacionados de forma reproduzível.

### Semana 5 — Fundamentos de banco e consultas

- **Aprender:** tabela, linha, coluna, chave primária/estrangeira, granularidade,
  `SELECT`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT` e valores nulos.
- **Praticar:** escrever consultas pequenas e prever o resultado antes de
  executá-las.
- **Entrega:** arquivo `.sql` com dez perguntas e consultas comentadas.
- **Pronto quando:** filtros e tipos de dados não produzem resultados ambíguos.

### Semana 6 — Agregações e segmentação

- **Aprender:** `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`,
  condições e tratamento de nulos.
- **Praticar:** calcular indicadores por tempo, produto e cliente.
- **Entrega:** tabela de definições das métricas e consultas correspondentes.
- **Pronto quando:** o nível de detalhe e o denominador de cada taxa estão claros.

### Semana 7 — Combinação e organização de consultas

- **Aprender:** `INNER JOIN`, `LEFT JOIN`, cardinalidade, duplicação acidental,
  subconsultas, CTEs e introdução a funções de janela.
- **Praticar:** combinar pedidos, clientes e produtos; conferir contagens antes e
  depois de cada `JOIN`.
- **Entrega:** consulta em etapas, com verificações de qualidade comentadas.
- **Pronto quando:** nenhuma multiplicação de linhas fica sem explicação.

### Semana 8 — Projeto 2: comportamento de clientes em SQL

- **Pergunta sugerida:** quais segmentos apresentam maior recorrência, ticket e
  intervalo entre compras?
- **Construir:** esquema simples, script de carga ou instrução de origem, queries
  de análise e síntese dos achados.
- **Publicar:** `README.md`, `schema.sql`, `analysis.sql`, dicionário e resultados
  em CSV ou imagem.
- **Pronto quando:** outra pessoa consegue recriar e revisar as consultas.
- **Fontes do mês:** S1, S2, S3, S4, S5 e S6.

## Mês 3 — Power BI, modelagem e comunicação

**Objetivo do mês:** construir um dashboard que responda perguntas e conduza a
uma decisão.

### Semana 9 — Preparação com Power Query

- **Aprender:** importação, tipos, etapas, tratamento, combinação e atualização.
- **Praticar:** refazer a limpeza do projeto mensal de forma rastreável.
- **Entrega:** log de transformação e comparação entre base bruta e tratada.
- **Pronto quando:** atualizar a fonte não exige repetir manualmente a limpeza.

### Semana 10 — Modelo de dados

- **Aprender:** fatos, dimensões, esquema estrela, relacionamentos, cardinalidade,
  tabela calendário e granularidade.
- **Praticar:** desenhar o modelo antes de criar visuais.
- **Entrega:** diagrama do modelo e dicionário de campos.
- **Pronto quando:** cada relacionamento tem justificativa e filtro previsível.

### Semana 11 — Medidas e visualização

- **Aprender:** diferença entre coluna e medida, contexto de filtro, medidas DAX
  essenciais, seleção de gráfico, hierarquia visual e acessibilidade.
- **Praticar:** criar uma página de visão geral e uma de diagnóstico.
- **Entrega:** catálogo de métricas com fórmula e interpretação.
- **Pronto quando:** não há gráfico sem pergunta nem KPI sem definição.

### Semana 12 — Projeto 3: dashboard executivo

- **Pergunta sugerida:** onde o desempenho está fora da meta e qual recorte
  merece investigação?
- **Construir:** modelo, medidas, visão executiva, página de detalhe, filtros e
  texto com conclusão.
- **Publicar:** arquivo do projeto quando a licença permitir, capturas, dicionário
  e README com decisões de design.
- **Pronto quando:** é possível apresentar contexto, dois achados, limites e uma
  ação em três minutos.
- **Fontes do mês:** S1, S2, S3, S4 e S6.

## Mês 4 — Python e análise exploratória reproduzível

**Objetivo do mês:** usar código para preparar, explorar e documentar uma análise
que possa ser executada novamente.

### Semana 13 — Ambiente e fundamentos

- **Aprender:** Python básico necessário para análise, Jupyter, variáveis,
  estruturas, funções, importação e leitura de erros.
- **Praticar:** carregar um CSV e responder perguntas simples com código.
- **Entrega:** notebook curto com células organizadas e dependências registradas.

### Semana 14 — Limpeza com pandas

- **Aprender:** seleção, filtros, tipos, datas, ausências, duplicidades, `merge`,
  `groupby` e transformação.
- **Praticar:** criar funções pequenas para verificações repetidas.
- **Entrega:** relatório de qualidade antes/depois e base tratada.
- **Pronto quando:** mudanças relevantes foram justificadas e são reproduzíveis.

### Semana 15 — EDA e visualização

- **Aprender:** distribuição, segmentação, outliers, relações, gráficos e
  interpretação cuidadosa.
- **Praticar:** formular hipótese antes de cada gráfico e registrar a conclusão
  depois.
- **Entrega:** notebook com perguntas, gráficos e uma seção de limitações.
- **Pronto quando:** a conclusão não ultrapassa o que os dados permitem afirmar.

### Semana 16 — Projeto 4: análise exploratória

- **Pergunta sugerida:** quais fatores estão associados ao comportamento de uma
  métrica relevante em um dataset público?
- **Construir:** aquisição, dicionário, qualidade, EDA, achados e recomendação de
  próxima análise.
- **Publicar:** notebook, `requirements.txt` ou instruções de ambiente, dados ou
  link de origem e README.
- **Pronto quando:** o notebook executa do início ao fim e separa observação de
  hipótese causal.
- **Fontes do mês:** S1, S3, S4, S5 e S7.

## Mês 5 — Projeto integrado e portfólio

**Objetivo do mês:** mostrar o ciclo completo e tornar o raciocínio fácil de
avaliar.

### Semana 17 — GitHub e documentação

- **Aprender:** estrutura de repositório, commits, README orientado a resultado,
  licença/uso dos dados, instruções de reprodução e proteção de dados sensíveis.
- **Praticar:** revisar os quatro projetos anteriores com o mesmo padrão.
- **Entrega:** template pessoal de README e checklist de publicação.

### Semana 18 — Definição do case integrado

- **Fazer:** escolher domínio, público, decisão, pergunta, métricas, fonte dos
  dados e duas ferramentas complementares.
- **Entrega:** plano de análise com riscos e definição de pronto.
- **Pronto quando:** o escopo cabe em duas semanas de construção.

### Semana 19 — Execução e validação

- **Fazer:** tratar, consultar, analisar, visualizar e validar; manter registro de
  decisões e resultados inesperados.
- **Entrega:** análise funcional e checklist de qualidade preenchido.
- **Pronto quando:** números principais foram conferidos por método alternativo
  ou amostra manual.

### Semana 20 — Projeto 5: publicação e narrativa

- **Construir:** README com problema, dados, método, qualidade, achados,
  visualizações, recomendação, limitações e próximos passos.
- **Ensaiar:** apresentação de três e dez minutos.
- **Pedir revisão:** usar a rubrica abaixo e corrigir os itens de maior impacto.
- **Fontes do mês:** S3, S5, S6 e S7.

## Mês 6 — Consolidação e entrada no mercado

**Objetivo do mês:** transformar projetos em uma narrativa profissional e usar o
feedback de vagas para orientar o próximo ciclo.

### Semana 21 — Posicionamento

- Mapear dez vagas-alvo e contar competências recorrentes.
- Adaptar currículo e perfil profissional com evidências dos projetos.
- Escrever uma apresentação curta: problema que gosta de resolver, competências
  demonstradas e próximo passo desejado.
- **Entrega:** matriz vaga × competência × evidência × lacuna.

### Semana 22 — Entrevistas técnicas e de negócio

- Revisar SQL, métricas, estatística, qualidade, visualização e decisões dos
  projetos.
- Praticar respostas no formato: contexto, decisão, ação, resultado e limite.
- **Entrega:** banco de 20 perguntas com respostas próprias revisadas.

### Semana 23 — Candidaturas e networking

- Iniciar candidaturas coerentes com o nível e registrar versão do currículo,
  requisitos, retorno e lacunas.
- Participar de comunidades e pedir feedback específico sobre um projeto.
- **Entrega:** pipeline pessoal sem dados sensíveis no repositório público.

### Semana 24 — Retrospectiva e próximo ciclo

- Reexecutar o diagnóstico inicial.
- Comparar evidências, não apenas sensação de progresso.
- Escolher uma especialização guiada por vagas e interesse: BI, produto,
  marketing, finanças, operações ou outra área.
- **Entrega:** retrospectiva com conquistas, lacunas, feedback e plano de 12
  semanas seguinte.
- **Fontes do mês:** S2, S3, S4, S5, S6 e S7.

## Rubrica para projetos de portfólio

Avalie cada critério de 0 a 2: `0 = ausente`, `1 = parcial`, `2 = claro e
verificável`.

| Critério | Pergunta de verificação |
|---|---|
| Problema | A decisão e a pergunta de negócio estão claras? |
| Dados | Origem, granularidade, campos e limitações estão documentados? |
| Qualidade | Ausências, duplicidades, tipos, chaves e regras foram verificadas? |
| Método | As etapas e escolhas são justificadas e reproduzíveis? |
| Análise | Métricas e comparações respondem à pergunta? |
| Visualização | Cada visual tem propósito, leitura clara e unidade correta? |
| Conclusão | O texto separa achado, interpretação e hipótese? |
| Ação | Existe recomendação ou próximo passo ligado à evidência? |
| Limitações | O projeto diz o que não pode concluir? |
| Comunicação | README e apresentação ajudam outra pessoa a avaliar o trabalho? |

**Meta sugerida:** pelo menos 16/20 e nenhum zero em problema, dados, qualidade,
conclusão ou limitações.

## Glossário

### Análise descritiva

Organiza métricas e tendências para responder **o que aconteceu**.

### Análise diagnóstica

Compara recortes, relações e processos para investigar **por que aconteceu**,
sem transformar associação em causalidade automaticamente.

### Análise preditiva

Estima resultados futuros ou desconhecidos a partir de padrões observados e
hipóteses de modelagem.

### Análise prescritiva

Avalia ações possíveis e procura indicar **o que fazer**, considerando objetivos
e restrições.

### Banco de dados relacional

Conjunto de tabelas relacionadas por chaves, normalmente consultado com SQL.

### Dashboard

Interface visual que reúne indicadores necessários para monitorar uma situação
ou apoiar uma decisão. Não é apenas uma coleção de gráficos.

### Dicionário de dados

Documento que descreve campos, tipos, unidades, regras, valores e origem.

### EDA — Exploratory Data Analysis

Exploração inicial e iterativa usada para entender distribuição, qualidade,
padrões, relações e anomalias antes de conclusões mais formais.

### ETL — Extract, Transform, Load

Processo de extrair dados, transformá-los conforme regras e carregá-los em outro
destino.

### Granularidade

O que cada linha representa. Confundir granularidades pode duplicar valores e
invalidar métricas.

### Insight acionável

Descoberta que, com contexto e limitações claros, muda ou orienta uma decisão.

### KPI — Key Performance Indicator

Indicador-chave ligado a um objetivo. Nem toda métrica é um KPI.

### Modelagem de dados

Organização de entidades, campos e relacionamentos para tornar uso e análise
coerentes.

### Portfólio

Coleção curada de projetos que demonstra não só o resultado, mas também o
problema, o processo, as decisões e a comunicação.

### Storytelling com dados

Estrutura de comunicação que conecta contexto, evidência, significado e ação
sem distorcer os dados.

### Stakeholder

Pessoa ou grupo afetado pela análise ou responsável por usar seu resultado.

## Prompts para futuras revisões

### Planejar a semana

```text
Com base no plano de 24 semanas e somente nas fontes do caderno, transforme a
semana [número] em quatro sessões de estudo. Tenho [horas] disponíveis e meu
nível atual é [descrição]. Inclua objetivo, atividade, entrega, teste de domínio
e critério de parada. Preserve o escopo e diga o que não cabe nesta semana.
```

### Revisar uma explicação própria

```text
Vou explicar [conceito] com minhas palavras. Avalie separadamente correção,
clareza, precisão e aplicação. Aponte a menor correção necessária, faça uma
pergunta que teste meu ponto fraco e só depois apresente uma resposta-modelo com
referência às fontes.
```

### Criar estudo de caso

```text
Crie um pequeno estudo de caso sobre [domínio] para praticar [competência].
Inclua contexto, decisão, esquema dos dados, cinco perguntas progressivas,
armadilhas de qualidade e rubrica. Não resolva antes da minha tentativa.
```

### Verificar uma conclusão

```text
Analise esta conclusão: [texto]. Separe fatos observados, interpretações,
hipóteses causais e recomendações. Identifique saltos lógicos, evidência ausente
e uma forma de testar cada hipótese. Não reescreva até terminar o diagnóstico.
```

### Preparar apresentação

```text
Transforme este README de projeto em uma apresentação oral de três minutos para
uma entrevista de Analista de Dados Júnior. Preserve problema, método, principal
achado, impacto, limitação e aprendizado. Depois faça cinco perguntas difíceis
que um entrevistador poderia usar para verificar se fui eu quem fez a análise.
```

### Gerar retrospectiva

```text
Conduza uma retrospectiva da semana. Pergunte uma coisa por vez sobre: entrega,
evidência de domínio, erro mais útil, ponto ainda frágil, decisão de escopo e
próximo experimento. Ao final, sintetize manter, parar, começar e o plano de
recuperação para a principal lacuna.
```

## Checklist de prontidão para a primeira vaga

- [ ] Consigo transformar uma demanda vaga em pergunta e métrica.
- [ ] Sei inspecionar e documentar problemas de qualidade de dados.
- [ ] Escrevo consultas com filtros, agregações e `JOIN` sem depender de cópia.
- [ ] Sei explicar granularidade e conferir duplicação após combinações.
- [ ] Construo um dashboard com público e decisão definidos.
- [ ] Uso estatística descritiva sem exagerar conclusões causais.
- [ ] Tenho um notebook Python que executa do começo ao fim.
- [ ] Meus repositórios contêm dados/origem, método, resultados e limitações.
- [ ] Consigo apresentar três projetos e justificar escolhas.
- [ ] Analisei vagas reais e sei quais lacunas são prioritárias.
- [ ] Tenho uma rotina de prática e candidatura que pode ser mantida.

Marcar tudo não garante uma vaga; os itens servem para orientar prática e revelar
lacunas concretas.

## Referências do caderno

**Fontes textuais principais da curadoria:** S1, S2, S3, S4 e S5.

**Vídeos complementares:** S6 e S7.

- **S1:** [Data Analyst Roadmap — roadmap.sh](https://roadmap.sh/data-analyst)
- **S2:** [Analista de dados: o que faz e como se tornar — Insper](https://www.insper.edu.br/pt/conteudos/tecnologia/analista-de-dados)
- **S3:** [Os 5 passos para iniciar sua carreira — Data Science Academy](https://blog.dsacademy.com.br/analista-de-dados-por-onde-comecar-em-5_passos/)
- **S4:** [Analista de dados: tudo sobre a profissão — Quero Bolsa](https://querobolsa.com.br/carreiras-e-profissoes/analista-de-dados)
- **S5:** [Como se tornar analista de dados em 2026 — DataCamp](https://www.datacamp.com/pt/blog/how-to-become-a-data-analyst)
- **S6:** [Analista de Dados em 6 meses — Hashtag Treinamentos](https://www.youtube.com/watch?v=u8n2lN3c9lI)
- **S7:** [Roadmap de Dados 2026 — Asimov Dados](https://www.youtube.com/watch?v=vqxOGyST_ak)

Fontes acessadas em **11 de agosto de 2026**.
