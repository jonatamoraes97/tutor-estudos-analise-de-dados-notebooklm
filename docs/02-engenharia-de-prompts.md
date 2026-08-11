# Engenharia de prompts e troubleshooting

## Objetivo

Configurar o NotebookLM como um **tutor de estudos**, não apenas como gerador de
resumos ou de um roadmap. Os prompts foram desenhados para diagnosticar,
explicar, esperar uma tentativa, oferecer feedback, comparar fontes, transformar
recomendações em prática e revisar o entendimento do estudante.

## Estrutura adotada

Um prompt eficaz neste caderno contém seis elementos:

1. **Papel:** quem a IA deve simular, como tutor ou analista sênior.
2. **Contexto:** nível atual, objetivo e disponibilidade do estudante.
3. **Tarefa:** uma ação específica e verificável.
4. **Restrições:** escopo, prioridades e o que não deve ser inventado.
5. **Formato:** tabela, checklist, quiz ou roteiro.
6. **Evidência:** solicitação de citações e indicação de divergências.

Modelo-base:

```text
Atue como [papel]. Considere que [contexto]. Sua tarefa é [ação].
Respeite [restrições]. Responda em [formato]. Use primeiro as cinco fontes
principais, associe cada recomendação à fonte correspondente e sinalize lacunas
ou conflitos. Avise se recorrer a uma leitura complementar.
```

## Registro de testes

### Teste 0 — Resumo automático x tutor interativo

**Comportamento inicial observado:** ao receber as sete fontes, o NotebookLM
produziu uma síntese útil sobre duas rotas de estudo. A resposta comparou o
caminho Excel → SQL → Power BI com uma abordagem que dá mais espaço a Python e
destacou prática e problemas de negócio.

**Dificuldade:** o resumo era informativo, mas passivo. Ele não verificava o que
o estudante sabia, não esperava uma tentativa e não acompanhava progresso. Isso
respondia “o que estudar”, mas não cumpria sozinho o objetivo de criar um tutor.

**Refinamento adotado:** criar um prompt mestre com diagnóstico, modos de sessão,
feedback progressivo, encerramento e registro. A configuração final está no
[guia do tutor](04-guia-do-tutor.md).

**Mudança produzida no projeto:** o roadmap passou a ser uma saída do tutor. O
produto principal passou a ser o ciclo diagnóstico → explicação → tentativa →
feedback → correção → próxima ação.

**Referências predominantes na síntese inicial:** vídeos complementares S6 e S7,
conferidos com as fontes textuais S1, S2 e S3.

### Teste 1 — Construção do roadmap

**Pergunta estratégica:** em qual ordem uma pessoa iniciante deve estudar e o
que precisa entregar a cada etapa?

**Versão inicial**

```text
Crie um roadmap para eu me tornar analista de dados em seis meses.
```

**Problema observado:** a formulação aberta favorece uma lista extensa de
ferramentas, não estabelece carga horária e não define como comprovar o
aprendizado. Recomendações divergentes podem aparecer como se fossem
equivalentes.

**Versão refinada**

```text
Atue como tutor de carreira em análise de dados. Com base somente nas fontes
selecionadas, crie um plano de 24 semanas para uma pessoa iniciante que dispõe
de 8 a 10 horas por semana. Priorize fundamentos de negócio, Excel, estatística
descritiva, SQL, Power BI, Python e portfólio. Para cada semana, informe:
objetivo, tópicos, prática, entrega verificável e fonte de apoio. Não inclua
machine learning antes desses fundamentos. Sinalize recomendações conflitantes
e não prometa contratação ao fim do período.
```

**Resultado consolidado:** a resposta passou a ter seis etapas progressivas e
uma evidência mensal. A restrição a 24 semanas forçou priorização e a exigência
de entrega transformou “estudar SQL” em consultas reproduzíveis ligadas a
perguntas de negócio.

**Referências textuais predominantes:** S1, S3 e S5. **Vídeos
complementares:** S6 e S7.

### Teste 2 — Caminho tradicional x caminho com Python

**Pergunta estratégica:** é melhor começar por Excel/Power BI ou por Python?

**Versão inicial**

```text
Qual caminho é melhor: Excel, SQL e Power BI ou Python?
```

**Problema observado:** “melhor” não define critério e incentiva uma conclusão
binária.

**Versão refinada**

```text
Compare dois caminhos para uma pessoa iniciante: (A) Excel → SQL → Power BI e
(B) Python → SQL → bibliotecas de visualização. Use uma tabela com: tempo até a
primeira entrega, curva de aprendizagem, tipos de problema atendidos,
automação, comunicação com áreas de negócio, valor para portfólio e riscos.
Depois proponha uma rota híbrida de 24 semanas. Diferencie o que é consenso das
fontes do que é inferência pedagógica.
```

**Resultado consolidado:** a comparação mostrou que a rota A reduz o tempo até
um dashboard de negócio, enquanto a rota B amplia flexibilidade e
reprodutibilidade. A síntese adotou uma rota híbrida: fundamentos tabulares e
SQL primeiro, visualização depois e Python quando já existe um problema para
resolver.

**Referências textuais predominantes:** S1, S2, S4 e S5. **Vídeos
complementares:** S6 e S7.

### Teste 3 — Portfólio sem experiência profissional

**Pergunta estratégica:** como provar competência antes da primeira vaga?

**Versão inicial**

```text
Como montar um portfólio para atrair recrutadores sem experiência?
```

**Problema observado:** ideias genéricas de projetos não explicam problema,
processo, evidência ou critério de qualidade.

**Versão refinada**

```text
Com base nas fontes, proponha cinco projetos progressivos para uma pessoa sem
experiência profissional. Para cada projeto, informe: pergunta de negócio,
fonte possível de dados públicos, competências demonstradas, etapas, arquivos
que devem ir para o GitHub, três verificações de qualidade e como apresentar o
resultado em três minutos. Evite projetos genéricos sem decisão associada.
```

**Resultado consolidado:** os projetos foram transformados em estudos de caso.
Cada um precisa conter pergunta, dados, limpeza, análise, visualização,
conclusões, limitações e recomendação. O README tornou-se parte do produto, não
um detalhe posterior.

**Referências principais:** S3 e S5.

### Teste 4 — Revisão ativa

**Pergunta estratégica:** como saber se um assunto foi entendido e não apenas
reconhecido?

**Versão inicial**

```text
Faça um resumo de SQL para analistas.
```

**Problema observado:** ler outro resumo mantém o estudante passivo e não revela
erros de raciocínio.

**Versão refinada**

```text
Atue como tutor socrático. Avalie meu entendimento de SQL para análise de dados
com oito questões progressivas sobre SELECT, filtros, agregações, JOIN, CTE e
funções de janela. Faça uma pergunta por vez. Depois da minha resposta, classifique
como correta, parcial ou incorreta; explique o ponto central; dê um microexemplo;
e indique qual conceito revisar. Ao final, crie um plano de reforço de 90 minutos.
```

**Resultado consolidado:** a saída deixou de ser material de leitura e passou a
ser um ciclo de recuperação: resposta, feedback, exemplo e próxima ação.

**Referências predominantes:** S1, S2, S3, S4 e S5.

### Teste 5 — Conflitos entre fontes

**Pergunta estratégica:** o que fazer quando as fontes apresentam orientações
diferentes?

**Versão inicial**

```text
Preciso de faculdade para ser analista de dados?
```

**Problema observado:** uma resposta categórica apagaria diferenças de contexto
entre formação recomendada, exigência de uma vaga e possibilidade de uma
trajetória alternativa.

**Versão refinada**

```text
Compare o que cada fonte afirma sobre formação acadêmica para Analista de
Dados. Crie uma tabela com: afirmação, fonte, força da linguagem (obrigatório,
recomendado ou possível), contexto e possível viés. Não produza uma resposta
binária. Termine com decisões seguras para alguém planejando candidaturas no
Brasil e indique o que só pode ser confirmado em vagas reais.
```

**Resultado consolidado:** a resposta preservou a divergência. A conclusão
segura foi combinar estudo estruturado, projetos e análise das vagas-alvo, sem
prometer que o portfólio sempre substitui diploma nem que toda vaga o exige.

**Referências principais:** S2, S4 e S5.

## Troubleshooting

### 1. A resposta mistura opinião e evidência

**Sintoma:** recomendações aparecem sem indicar se foram ditas pela fonte ou
inferidas pelo modelo.

**Correção:** acrescentar:

```text
Rotule cada item como CONSENSO DAS FONTES, RECOMENDAÇÃO DE UMA FONTE ou
INFERÊNCIA. Inclua a referência ao lado de cada afirmação relevante.
```

### 2. A IA cria um plano impossível de cumprir

**Sintoma:** várias ferramentas, cursos e projetos são colocados na mesma
semana.

**Correção:** fixar horas, limitar tópicos em andamento e exigir uma entrega:

```text
O limite é de 8 horas nesta semana. Escolha no máximo dois conceitos novos e
uma única entrega. Explique o que foi adiado e por quê.
```

### 3. A resposta é genérica

**Sintoma:** aparecem verbos como “estude”, “pratique” e “crie projetos” sem
definição de pronto.

**Correção:** pedir artefato, teste e rubrica:

```text
Para cada recomendação, inclua um artefato observável, um teste de entendimento
e três critérios objetivos de conclusão.
```

### 4. A ferramenta preferida vira solução para tudo

**Sintoma:** Python, Power BI ou outra tecnologia é recomendada sem relação com
o problema.

**Correção:** inverter a ordem do raciocínio:

```text
Comece pela decisão de negócio e pelo tipo de dado. Só depois escolha a
ferramenta. Inclua uma alternativa mais simples e justifique a escolha.
```

### 5. A resposta extrapola as fontes

**Sintoma:** surgem salários, estatísticas de contratação ou garantias não
presentes no conjunto selecionado.

**Correção:** restringir e permitir que o modelo assuma a lacuna:

```text
Use somente as fontes do caderno. Se a evidência não for suficiente, escreva
“não sustentado pelas fontes” e diga qual informação adicional seria necessária.
```

### 6. As citações existem, mas não sustentam a frase

**Sintoma:** a referência é próxima do tema, porém não comprova a conclusão.

**Correção manual:** abrir a passagem citada, reduzir o alcance da afirmação ou
excluí-la. A presença de citação não substitui a leitura da fonte.

## Prompts reutilizáveis

### Diagnóstico inicial

```text
Atue como tutor de Análise de Dados. Faça até dez perguntas para diagnosticar
meu nível em negócio, planilhas, estatística, SQL, visualização, Python e
comunicação. Faça uma por vez e adapte a seguinte à resposta. No final, monte
uma matriz: competência, evidência observada, lacuna, prioridade e primeira
atividade. Não confunda familiaridade declarada com domínio demonstrado.
```

### Explicação em camadas

```text
Explique [conceito] em três camadas: (1) analogia curta, (2) explicação técnica,
(3) exemplo aplicado a uma decisão de negócio. Depois apresente um erro comum,
uma pergunta de verificação e a referência usada.
```

### Geração de exercícios

```text
Crie três exercícios progressivos sobre [tema] usando o mesmo pequeno cenário de
negócio. O primeiro deve verificar o fundamento; o segundo, aplicação; o
terceiro, decisão e comunicação. Não mostre o gabarito até eu responder. Depois
avalie método, resultado e interpretação separadamente.
```

### Revisão de dashboard

```text
Revise esta descrição/imagem de dashboard considerando: pergunta de negócio,
público, definição das métricas, qualidade dos dados, escolha de gráficos,
hierarquia visual, filtros, acessibilidade, interpretação e ação sugerida.
Classifique os problemas por impacto e proponha a menor correção suficiente.
```

### Simulação de entrevista

```text
Simule uma entrevista para Analista de Dados Júnior baseada nas competências das
fontes. Alterne perguntas de negócio, SQL, estatística, visualização e projeto.
Faça uma pergunta por vez. Depois de cada resposta, avalie clareza, correção,
profundidade e honestidade sobre limitações. Ao final, indique três prioridades
de estudo e um exercício para cada uma.
```

## Checklist antes de aceitar uma resposta

- [ ] A resposta usa apenas as fontes selecionadas ou identifica a extrapolação.
- [ ] Afirmações importantes podem ser rastreadas até uma passagem pertinente.
- [ ] Divergências foram mostradas.
- [ ] O plano respeita tempo e nível do estudante.
- [ ] Cada etapa gera prática e uma entrega observável.
- [ ] Limitações e premissas estão explícitas.
- [ ] A resposta foi reescrita com palavras próprias após a conferência.

## Principal aprendizado

O melhor prompt não é o mais longo; é o que reduz a ambiguidade que afeta a
decisão. Neste projeto, as maiores melhorias vieram de informar **para quem** é o
plano, **quanto tempo** existe, **qual evidência** deve ser produzida e **como as
fontes devem ser tratadas**.
