# Tutor de Estudos para Ingressar em Análise de Dados

> Caderno temático no NotebookLM para diagnosticar conhecimentos, explicar
> conceitos, propor práticas, revisar projetos e orientar a próxima etapa de
> estudo.

**Status:** concluído | **Ferramenta de apoio:** NotebookLM | **Idioma:** pt-BR

## Sobre o projeto

Este repositório é a entrega do desafio de criação de um **Caderno Temático no
NotebookLM**. Ele parte do objetivo definido para o projeto:

> **Criar um tutor que possa me auxiliar nos estudos para entrar na área de
> Análise de Dados.**

O problema central não é apenas montar um cronograma. É configurar um tutor que
ajude uma pessoa iniciante a **planejar, estudar, praticar, receber feedback e
revisar** conteúdos com base em fontes rastreáveis. O plano de seis meses é uma
das saídas desse tutor, não o produto principal.

O caderno contém sete materiais. Para respeitar o recorte de **três a cinco
fontes em texto ou PDF** indicado no enunciado, a entrega adota as cinco fontes
textuais como principais — **S1, S2, S3, S4 e S5**. Os vídeos **S6 e S7**
permanecem identificados como materiais complementares e não integram o núcleo
da curadoria exigida.

<details>
<summary>Ver evidência do caderno no NotebookLM</summary>

![Caderno Roadmap for Data Analysts no NotebookLM](assets/notebooklm-caderno.png)

</details>

<details>
<summary>Ver enunciado usado como checklist da entrega</summary>

![Enunciado do desafio de Caderno Temático no NotebookLM](assets/desafio-dio.png)

</details>

## Objetivos do tutor

- Diagnosticar o conhecimento atual antes de recomendar conteúdo.
- Explicar conceitos de Análise de Dados em camadas e com referências.
- Conduzir estudo ativo por perguntas, exercícios e feedback progressivo.
- Montar planos semanais compatíveis com o tempo disponível.
- Revisar análises e projetos sem fazer o trabalho no lugar do estudante.
- Identificar lacunas, registrar progresso e recomendar a próxima ação.
- Apoiar a aprendizagem de negócio, Excel, SQL, Power BI, estatística, Python,
  comunicação e portfólio.

### Perfil usado na configuração

O tutor foi configurado para uma pessoa iniciante, interessada em entrar na área
e com **8 a 10 horas semanais**. Esse perfil é uma premissa ajustável: antes de
cada plano, o tutor deve confirmar objetivo, conhecimento atual, tempo e
evidência que o estudante pretende produzir.

## Entregáveis

| Entregável | Conteúdo | Arquivo |
|---|---|---|
| Curadoria | Cinco fontes principais, duas complementares, critérios e limitações | [Curadoria de fontes](docs/01-curadoria-de-fontes.md) |
| Engenharia de prompts | Perguntas estratégicas, refinamentos, resultados e troubleshooting | [Engenharia de prompts](docs/02-engenharia-de-prompts.md) |
| Tutor de estudos | Prompt mestre, modos de uso, comandos e modelo de sessão | [Guia do tutor](docs/04-guia-do-tutor.md) |
| Miniguia final | Resumo, plano de 24 semanas, portfólio, glossário e prompts reutilizáveis | [Miniguia de estudos](docs/03-miniguia-de-estudos.md) |

### Aderência ao enunciado

| Requisito da atividade | Como foi atendido |
|---|---|
| Contexto e objetivos | Objetivo original reproduzido e tutor definido como produto principal |
| Curadoria de 3 a 5 fontes | Cinco fontes principais; duas leituras extras separadas e identificadas |
| Engenharia de prompts | Perguntas, versões, sínteses de resultado, referências e troubleshooting documentados |
| Miniguia final | Resumo, glossário, prompts reutilizáveis e roteiro prático de estudo |
| Uso ativo da IA | Diagnóstico, tentativa antes do gabarito, feedback, revisão e registro de progresso |

## Como o caderno foi construído

```mermaid
flowchart LR
    A["5 fontes principais + 2 complementares"] --> B["Caderno no NotebookLM"]
    B --> C["Tutor: diagnosticar, explicar e praticar"]
    C --> D["Tutor: revisar e acompanhar"]
    D --> E["Miniguia, projetos e plano de 24 semanas"]
```

1. As fontes foram escolhidas por relevância, complementaridade, aplicação
   prática e acesso aberto.
2. Cada recomendação importante foi comparada com mais de uma fonte.
3. Divergências — como a necessidade de diploma e a ordem entre Power BI e
   Python — foram mantidas visíveis, em vez de apagadas.
4. Os prompts foram refinados para diagnosticar antes de ensinar, pedir uma
   tentativa antes de mostrar respostas e citar as fontes usadas.
5. O tutor foi organizado em modos de diagnóstico, explicação, prática, revisão,
   projeto, planejamento e simulado.
6. O roadmap de 24 semanas foi produzido como aplicação prática do tutor.

## Curadoria das fontes

| ID | Fonte principal | Tipo | Por que entrou na curadoria |
|---|---|---|---|
| S1 | [Data Analyst Roadmap — roadmap.sh](https://roadmap.sh/data-analyst) | Roadmap | Oferece uma visão ampla do ciclo de análise e das competências técnicas. |
| S2 | [Analista de dados: o que faz e como se tornar — Insper](https://www.insper.edu.br/pt/conteudos/tecnologia/analista-de-dados) | Guia de carreira | Aproxima formação, atividades profissionais, negócio, SQL, ETL e Power BI. |
| S3 | [Os 5 passos para iniciar sua carreira — Data Science Academy](https://blog.dsacademy.com.br/analista-de-dados-por-onde-comecar-em-5_passos/) | Artigo | Relaciona fundamentos, projetos, visualização, portfólio e candidatura a vagas. |
| S4 | [Analista de dados: tudo sobre a profissão — Quero Bolsa](https://querobolsa.com.br/carreiras-e-profissoes/analista-de-dados) | Guia de profissão | Resume rotina, áreas de atuação, formação e ferramentas usadas no trabalho. |
| S5 | [Como se tornar analista de dados em 2026 — DataCamp](https://www.datacamp.com/pt/blog/how-to-become-a-data-analyst) | Guia prático | Compara formas de aprendizagem e detalha prática, portfólio e busca por vagas. |

**Vídeos complementares presentes no caderno:** [S6 — Hashtag Treinamentos](https://www.youtube.com/watch?v=u8n2lN3c9lI) e [S7 — Asimov Dados](https://www.youtube.com/watch?v=vqxOGyST_ak). Eles foram usados para comparar propostas de seis meses, sem contar entre as cinco fontes textuais exigidas.

Análise completa, incluindo possíveis vieses e divergências: [docs/01-curadoria-de-fontes.md](docs/01-curadoria-de-fontes.md).

## O que as fontes dizem em conjunto

As fontes convergem em cinco ideias centrais:

1. **Ferramenta sem problema de negócio não basta.** O trabalho começa pela
   pergunta e termina em uma decisão ou recomendação.
2. **Limpeza e qualidade de dados são parte da análise.** Antes de calcular ou
   visualizar, é preciso verificar duplicidades, ausências, tipos e regras.
3. **SQL é uma competência central.** Bancos relacionais aparecem como base do
   trabalho cotidiano em várias fontes.
4. **Projetos transformam estudo em evidência.** Exercícios ensinam comandos;
   projetos mostram raciocínio, escolhas e comunicação.
5. **Comunicação é uma habilidade técnica do analista.** Um dashboard sem
   contexto, conclusão e recomendação não completa o ciclo analítico.

Há também diferenças úteis. Algumas fontes enfatizam Excel, SQL e Power BI como
rota inicial; outras dão mais espaço a Python. Algumas valorizam formação
acadêmica; outras observam que experiência demonstrável pode compensar a falta
de um diploma em parte das vagas. A síntese adotada aqui não escolhe um extremo:
começa com uma pilha enxuta para gerar resultados e adiciona Python quando os
fundamentos já podem ser aplicados.

## Engenharia de prompts

O padrão que produziu respostas mais úteis foi:

> **papel + contexto do estudante + tarefa + restrições + formato de saída +
> exigência de evidências**

Exemplo de ativação do tutor:

```text
Atue como meu tutor de estudos para entrada em Análise de Dados. Use primeiro as
cinco fontes textuais principais do caderno. Antes de ensinar, pergunte meu objetivo da
sessão, conhecimento atual, tempo disponível e qual evidência quero produzir.
Faça uma pergunta por vez, espere minha tentativa e dê feedback antes da
resposta-modelo. Cite a fonte utilizada, sinalize divergências e termine com uma
síntese, uma verificação de aprendizagem e a próxima ação recomendada.
```

### Registro resumido dos testes

| Teste | Problema da primeira versão | Refinamento aplicado | Função no tutor |
|---|---|---|---|
| Diagnóstico | Conteúdo recomendado sem conhecer o estudante | Perguntas sobre nível, objetivo, tempo e evidência | Personalizar a sessão |
| Explicação | Resumo passivo | Explicação em camadas, exemplo e pergunta de checagem | Ensinar com compreensão |
| Prática | Resposta entregue imediatamente | Tentativa, pista, feedback e solução comentada | Preservar aprendizagem ativa |
| Projeto | Ideias genéricas | Problema de negócio, artefatos e rubrica | Produzir evidências de competência |
| Revisão | Afirmação categórica | Citações, divergências e plano de reforço | Corrigir erros e lacunas |

Os prompts completos, resultados sintetizados e casos de troubleshooting estão
em [docs/02-engenharia-de-prompts.md](docs/02-engenharia-de-prompts.md).

## Uma saída do tutor: plano em seis meses

Depois do diagnóstico do perfil e da comparação das fontes, o tutor pode gerar
um plano adaptável. O exemplo consolidado neste repositório é:

| Mês | Foco | Entrega principal | Critério de conclusão |
|---|---|---|---|
| 1 | Negócio, Excel e estatística descritiva | Análise de vendas em planilha | Base limpa, métricas corretas, tabela dinâmica e conclusão escrita |
| 2 | SQL e bancos relacionais | Estudo de caso com consultas SQL | Consultas reproduzíveis com filtros, agregações, `JOIN`, CTE e perguntas respondidas |
| 3 | Power BI e storytelling | Dashboard executivo | Modelo coerente, medidas essenciais, filtros úteis e recomendações claras |
| 4 | Python e análise exploratória | Notebook de EDA | Código organizado, limpeza documentada, gráficos e limitações explícitas |
| 5 | Projeto integrado e GitHub | Case de portfólio ponta a ponta | README com contexto, dados, método, achados, imagens e próximos passos |
| 6 | Consolidação e entrada no mercado | Portfólio revisado e rotina de candidatura | Projetos publicados, apresentação ensaiada e lacunas registradas |

### Cadência semanal sugerida

- **2 h — conceitos:** leitura, vídeo e anotações próprias;
- **4 h — prática:** exercícios e construção do projeto do mês;
- **1 h — revisão ativa:** explicar sem consultar, responder perguntas e corrigir
  erros;
- **1 a 3 h — documentação:** README, decisões, evidências e retrospectiva.

### Portfólio mínimo ao final

1. **Excel — desempenho comercial:** limpeza, indicadores, tabela dinâmica e
   uma recomendação de negócio.
2. **SQL — comportamento de clientes:** consultas que respondem perguntas
   explícitas, com arquivo `.sql` e explicação dos resultados.
3. **Power BI — painel executivo:** modelo de dados, medidas, filtros e narrativa
   orientada a decisão.
4. **Python — análise exploratória:** notebook reproduzível com qualidade de
   dados, estatística descritiva e visualizações.
5. **Projeto integrado:** do problema à recomendação, combinando pelo menos duas
   ferramentas e documentando limites da análise.

O cronograma semanal completo está no [miniguia](docs/03-miniguia-de-estudos.md).

## Glossário essencial

| Conceito | Definição curta |
|---|---|
| Análise descritiva | Explica o que aconteceu por meio de métricas e tendências. |
| Análise diagnóstica | Investiga por que um resultado aconteceu. |
| ETL | Extração, transformação e carga de dados entre sistemas. |
| SQL | Linguagem usada para consultar e manipular bancos relacionais. |
| KPI | Indicador ligado a um objetivo e a uma decisão de negócio. |
| EDA | Exploração sistemática dos dados antes de conclusões formais. |
| Dashboard | Visão visual e monitorável de métricas relevantes. |
| Granularidade | Nível de detalhe representado por cada linha de uma base. |
| `JOIN` | Operação que combina tabelas por campos relacionados. |
| Storytelling com dados | Comunicação que une contexto, evidência e ação sugerida. |
| Portfólio | Coleção de projetos que demonstra processo e competências. |
| Insight acionável | Descoberta que pode orientar uma decisão ou próximo passo. |

## Prompts reutilizáveis

### Tutor socrático

```text
Use somente as fontes selecionadas. Faça uma pergunta por vez sobre [tema].
Não entregue a resposta imediatamente: avalie meu raciocínio, dê uma pista e
só então mostre uma resposta-modelo curta com a referência utilizada.
```

### Revisão de projeto

```text
Atue como analista sênior e revise a descrição deste projeto: [colar texto].
Avalie problema de negócio, qualidade dos dados, método, clareza dos gráficos,
validade das conclusões e reprodutibilidade. Organize o feedback em: acertos,
riscos, correções prioritárias e definição de pronto. Baseie-se nas fontes.
```

### Plano de recuperação

```text
Tenho dificuldade em [tema], disponho de [horas] nesta semana e já consigo
[conhecimento atual]. Crie uma revisão com diagnóstico inicial, explicação,
três exercícios progressivos, gabarito comentado e critério para avançar.
Indique quais fontes do caderno apoiam cada etapa.
```

Mais modelos estão no final do [miniguia](docs/03-miniguia-de-estudos.md).

## Como saber se o tutor funcionou

O tutor cumpre seu objetivo quando o estudante consegue:

- explicar o que pretende aprender e por que isso importa;
- demonstrar o conhecimento atual antes de receber uma recomendação;
- responder, errar, receber feedback e tentar novamente;
- localizar a fonte que sustenta uma explicação;
- transformar uma demanda vaga em perguntas analíticas;
- explicar e verificar a qualidade de uma base;
- consultar dados relacionais com SQL;
- calcular e interpretar métricas sem confundir correlação com causalidade;
- construir uma visualização adequada à pergunta;
- comunicar achados, limitações e uma recomendação;
- reproduzir a análise a partir dos arquivos do repositório;
- defender as decisões de pelo menos três projetos do portfólio.

O tutor não deve medir sucesso pelo volume de respostas geradas. O resultado é a
evolução das explicações, exercícios e projetos produzidos pelo estudante. O
plano de seis meses é apenas uma estrutura possível para esse acompanhamento.

## Estrutura do repositório

```text
.
├── README.md
├── assets/
│   ├── desafio-dio.png
│   └── notebooklm-caderno.png
└── docs/
    ├── 01-curadoria-de-fontes.md
    ├── 02-engenharia-de-prompts.md
    ├── 03-miniguia-de-estudos.md
    └── 04-guia-do-tutor.md
```

## Como reproduzir o caderno

1. Crie um novo caderno no [NotebookLM](https://notebooklm.google.com/).
2. Adicione primeiro as cinco fontes principais listadas na curadoria.
3. Se desejar reproduzir exatamente a evidência apresentada, adicione também as
   duas leituras complementares.
4. Aguarde o processamento e cole o prompt mestre do [guia do tutor](docs/04-guia-do-tutor.md).
5. Comece pelo modo `DIAGNÓSTICO`; só depois solicite explicação, prática ou
   planejamento.
6. Confira cada resposta nas citações exibidas pelo NotebookLM.
7. Salve diagnósticos, feedbacks e retrospectivas como notas e gere materiais no
   Estúdio, como guia de estudo, mapa mental ou teste.
8. Registre no repositório as mudanças feitas após a validação humana.

## Limitações e uso responsável de IA

- O tutor sintetiza as fontes selecionadas; ele não representa todas as
  trajetórias possíveis nem garante contratação em seis meses.
- Informações de mercado, remuneração e ferramentas mudam. Por isso, vagas reais
  da região e da data da candidatura devem ser analisadas separadamente.
- Respostas de IA podem omitir contexto ou apresentar excesso de confiança. As
  citações devem ser abertas e verificadas antes de uma decisão.
- Nenhum prompt substitui a execução dos exercícios e projetos.

## Aprendizados do projeto

- Diagnosticar antes de explicar tornou o tutor mais útil do que gerar um guia
  genérico.
- Pedir evidências expôs diferenças entre fontes que um resumo simples apagava.
- Exigir uma tentativa antes do gabarito preservou a aprendizagem ativa.
- Definir uma entrega observável por sessão converteu intenção em prática.
- O roadmap funciona melhor como saída adaptável do tutor do que como objetivo
  único do projeto.

---

<details>
<summary>Fontes usadas no projeto</summary>

![Fontes](assets/01-fontes-principais.png)

</details>

<details>
<summary>Prompt Ativação do Tutor</summary>

![Ativação do Tutor](assets/02-ativacao-tutor.png)
![Ativação do Tutor2](assets/02-ativacao-tutor2)

</details>

<details>
<summary>Prompt Diagnóstico</summary>

![Diagnóstico](assets/03-diagnostico-sql.png)

</details>

<details>
<summary>Prompt Prática</summary>

![Prática](assets/04-pratica-feedback.png)

</details>

<details>
<summary>Ver Fontes</summary>

![Fontes](assets/05-resposta-com-fontes.png)

</details>
