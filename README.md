
<h1 align="center">🎯 Assistente Planner de Objetivos</h1>

<p align="center">
  <strong>Transformando objetivos em ações com inteligência artificial.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ChatGPT-74AA9C?style=for-the-badge&logo=openai&logoColor=white" alt="ChatGPT">
  <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Notion">
  <img src="https://img.shields.io/badge/Markdown-333333?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown">
  <img src="https://img.shields.io/badge/Santander-EC0000?style=for-the-badge" alt="Santander">
  <img src="https://img.shields.io/badge/DIO-6C22BD?style=for-the-badge" alt="DIO">
</p>

<p align="center">
  🎓 Santander Open Academy + DIO
  <br>
  Projeto final — Crie seu Assistente de IA
</p>

---

> ✨ Grandes objetivos começam com pequenas ações bem planejadas.

## 📑 Índice

- [🎯 Problema e diferencial](#1-problema-e-diferencial)
- [🛠️ Ferramentas](#2-ferramentas)
- [🔄 Fluxo de funcionamento](#3-fluxo-de-funcionamento)
- [📋 Instruções gerais](#4-instruções-gerais)
- [🗂️ Estrutura do Planner](#5-estrutura-do-planner)
- [🧠 Habilidades](#6-habilidades)
- [🚀 Demonstração prática](#7-demonstração-prática)
- [🔁 Como reutilizar](#8-como-reutilizar)
- [📸 Evidências visuais](#9-evidências-visuais)
- [📊 Resultado e limites](#10-resultado-e-limites)
- [📁 Estrutura do repositório](#11-estrutura-do-repositório)
- [👩‍💻 Autoria e créditos](#12-autoria-e-créditos)

---

## 1. Problema e diferencial

Objetivos amplos podem gerar listas dispersas, decisões esquecidas, dificuldades de organização e incertezas sobre qual deve ser o próximo passo.

O **Assistente Planner de Objetivos** foi desenvolvido para transformar essas intenções em planos organizados, realistas e acompanháveis.

Seu diferencial está na combinação de um Planner no Notion com cinco habilidades reutilizáveis de inteligência artificial, evitando a necessidade de repetir as mesmas instruções a cada conversa.

### 🔌 Integração entre ChatGPT e Notion

Um dos diferenciais implementados no projeto foi a utilização do plugin do Notion no ChatGPT, por meio do protocolo Model Context Protocol (MCP).

Essa integração permitiu criar e organizar componentes do Planner diretamente no Notion, reduzindo a necessidade de copiar e colar informações manualmente entre as ferramentas.

Essa funcionalidade também contempla uma das propostas de evolução sugeridas no desafio original da trilha.

### 💡 Principais benefícios

| Recurso | Benefício |
| --- | --- |
| 🎯 Definição de objetivos | Clareza sobre o resultado desejado |
| 📋 Plano de ação | Organização de tarefas e prioridades |
| 📅 Rotina | Distribuição realista das atividades |
| 🛡️ Obstáculos | Antecipação de dificuldades |
| 📊 Acompanhamento | Registro e revisão do progresso |
| 🔄 Habilidades reutilizáveis | Aplicação do método em diferentes objetivos |

---

## 2. Ferramentas

O projeto combina ferramentas acessíveis e complementares.

| Tecnologia | Aplicação |
| --- | --- |
| 🤖 **ChatGPT** | Interpretação, planejamento, análise e revisão de objetivos. |
| 🗂️ **Notion** | Organização das ações, armazenamento das habilidades e acompanhamento. |
| 📝 **Markdown** | Documentação estruturada e reutilizável. |
| 🐙 **GitHub** | Organização e disponibilização dos materiais do projeto. |
| 🔌 **Notion MCP** | Integração entre ChatGPT e Notion para criação e organização do Planner diretamente no workspace. |

O ChatGPT foi escolhido pela capacidade de interpretar instruções em linguagem natural e auxiliar no planejamento.

O Notion foi escolhido por oferecer um ambiente visual e flexível para organizar informações, registrar decisões e acompanhar tarefas.

---

## 3. Fluxo de funcionamento

O assistente utiliza cinco habilidades complementares, desde a compreensão inicial do objetivo até a revisão do planejamento.

```mermaid
flowchart TD
    A["Objetivo do usuário"] --> B["01 - Esclarecer"]
    B --> C["02 - Planejar"]
    C --> D["03 - Adaptar à rotina"]
    D --> E["04 - Antecipar obstáculos"]
    E --> F["05 - Revisar progresso"]
    F --> G["Plano atualizado"]
    G -.-> F

    classDef inicio fill:#6C22BD,color:#ffffff,stroke:#6C22BD
    classDef etapa fill:#2563EB,color:#ffffff,stroke:#2563EB
    classDef risco fill:#B45309,color:#ffffff,stroke:#B45309
    classDef resultado fill:#047857,color:#ffffff,stroke:#047857

    class A inicio
    class B,C,D,F etapa
    class E risco
    class G resultado
```

> [!TIP]
> O método não depende de um objetivo específico. Pode ser utilizado em estudos, carreira, negócios e projetos pessoais.

---

## 4. Instruções gerais

O comportamento do assistente é orientado pelos seguintes princípios:

- Compreender o objetivo antes de iniciar o planejamento.
- Solicitar informações essenciais que estejam faltando.
- Preservar as decisões já tomadas.
- Transformar objetivos em ações claras e executáveis.
- Organizar prioridades e dependências.
- Considerar a disponibilidade e as limitações do usuário.
- Identificar possíveis obstáculos e propor alternativas.
- Diferenciar fatos, estimativas e pendências.
- Não declarar tarefas concluídas sem evidências.
- Registrar decisões e indicar os próximos passos.

As habilidades possuem instruções específicas que complementam essas orientações.

---

## 5. Estrutura do Planner

O Planner foi desenvolvido no Notion utilizando uma base de dados denominada **Ações do objetivo — Planner**.

A versão originalmente exportada contém onze propriedades e sete registros demonstrativos.

A implementação utiliza uma única base de dados, sem relações entre bases independentes. A propriedade `Etapa` identifica as diferentes partes do método de planejamento.

### 📌 Propriedades da base

| Propriedade | Finalidade |
| --- | --- |
| Ação | Identificação da tarefa |
| Etapa | Parte do método de planejamento |
| Status | Situação atual |
| Prioridade | Ordem de importância |
| Prazo | Data planejada |
| Duração (min) | Tempo estimado |
| Frequência | Rotina ou recorrência |
| Obstáculo previsto | Dificuldade possível |
| Alternativa | Resposta ao obstáculo |
| Progresso (%) | Avanço registrado |
| Evidência / notas | Observações e registros |

### 🧩 Componentes do Planner

| Componente | Implementação |
| --- | --- |
| 📋 Plano de ação | Tarefas, prioridades e prazos |
| 📅 Rotina | Duração e frequência |
| 🛡️ Obstáculos | Riscos e alternativas |
| 📊 Acompanhamento | Status, progresso e evidências |

### 📥 Planner reutilizável

O arquivo abaixo disponibiliza uma versão demonstrativa adaptada da base exportada, com prazos fictícios e registro de revisão.

**[Acessar Planner de exemplo — CSV](planner-exemplo.csv)**

O arquivo pode ser importado no Notion como uma base independente. Os tipos de propriedades e visualizações podem precisar ser configurados após a importação.

---

## 6. Habilidades

As cinco habilidades organizam o processo de planejamento e podem ser utilizadas individualmente, conforme a necessidade do usuário.

### 🔍 Habilidade 01 — Esclarecer e registrar

Identifica o objetivo, os critérios de sucesso, os prazos e as restrições antes de iniciar o planejamento.

📄 [Consultar instruções](habilidades/01-esclarecer.md)

### 📋 Habilidade 02 — Plano de ação

Transforma um objetivo esclarecido em etapas e tarefas organizadas por prioridade, prazo e dependências.

📄 [Consultar instruções](habilidades/02-plano.md)

### 📅 Habilidade 03 — Adaptar à rotina

Distribui as atividades de acordo com a disponibilidade do usuário, considerando frequência, duração e limitações.

📄 [Consultar instruções](habilidades/03-rotina.md)

### 🛡️ Habilidade 04 — Obstáculos e alternativas

Identifica dificuldades que podem interferir na execução do plano e estabelece possíveis alternativas.

📄 [Consultar instruções](habilidades/04-obstaculos.md)

### 📊 Habilidade 05 — Revisar progresso

Compara o planejamento com o andamento observado, registra pendências e orienta os próximos passos.

📄 [Consultar instruções](habilidades/05-revisar.md)

> [!NOTE]
> As instruções disponibilizadas no repositório foram reconstruídas a partir das descrições e dos registros exportados do projeto original.

---

## 7. Demonstração prática

### 🏖️ Estudo de caso — Planejamento de férias

Para demonstrar o funcionamento do assistente, foi utilizado um cenário fictício de planejamento de uma viagem ao litoral brasileiro.

| Parâmetro | Definição |
| --- | --- |
| 👥 Participantes | Dois adultos fictícios |
| 📍 Destino | Litoral brasileiro |
| 📅 Período | 10 a 20 de janeiro de 2027 |
| 🌙 Duração | Dez noites |
| 💰 Orçamento demonstrativo | R$ 17.500 |
| 🎯 Objetivo | Organizar uma viagem de férias |

### Aplicação das habilidades

| Habilidade | Aplicação no estudo de caso |
| --- | --- |
| Esclarecer | Definir período, orçamento e preferências |
| Planejar | Organizar transporte, hospedagem, passeios e custos |
| Rotina | Distribuir atividades de preparação |
| Obstáculos | Prever indisponibilidade, mudanças climáticas e alterações de custos |
| Revisar | Identificar pendências e atualizar o planejamento |

O estudo de caso demonstra a transformação de uma intenção inicial em um planejamento estruturado, com tarefas, decisões, alternativas e acompanhamento.

### 🧪 Demonstrações e testes

Foram organizados exemplos de aplicação das cinco habilidades, incluindo entradas, respostas e avaliações.

**[Consultar demonstrações das habilidades](evidencias/demonstracao.md)**

> [!IMPORTANT]
> O objetivo deste estudo de caso é demonstrar o planejamento. Nenhuma reserva, contratação ou compra foi realizada.

---

## 8. Como reutilizar

O assistente foi desenvolvido para apoiar diferentes tipos de objetivos.

1. Crie uma cópia do Planner.
2. Defina um novo objetivo.
3. Acione a habilidade de esclarecimento.
4. Transforme o objetivo em um plano de ação.
5. Adapte as tarefas à rotina disponível.
6. Identifique obstáculos e alternativas.
7. Registre as decisões e revise o progresso periodicamente.

### 💡 Exemplos de aplicação

| Categoria | Objetivo possível |
| --- | --- |
| 📚 Estudos | Organizar um plano de aprendizado |
| 💼 Carreira | Preparar uma transição profissional |
| 🚀 Negócios | Planejar o lançamento de um produto |
| 💰 Finanças | Organizar uma meta de economia |
| ✈️ Viagens | Planejar férias |
| 💻 Tecnologia | Organizar um projeto de desenvolvimento |

---

## 9. Evidências visuais

As capturas de tela documentam etapas do desenvolvimento e da demonstração do assistente no Notion.

### 🧪 Cenário de teste

<p align="center">
  <img src="evidencias/imagens/acoes-cadastradas.png" alt="Cenário de teste da habilidade de planejamento" width="800">
</p>

<p align="center">
  <em>Figura 1 — Registro do cenário de teste e dos resultados esperados.</em>
</p>

---

### 🤖 Habilidade em execução

<p align="center">
  <img src="evidencias/imagens/habilidade.png" alt="Execução da habilidade de plano de ação no Notion" width="900">
</p>

<p align="center">
  <em>Figura 2 — Habilidade ativada, solicitação e resposta da inteligência artificial no Notion.</em>
</p>

---

### 📊 Resultados dos testes

<p align="center">
  <img src="evidencias/imagens/testes.png" alt="Registro dos resultados dos testes das cinco habilidades" width="800">
</p>

<p align="center">
  <em>Figura 3 — Registro dos resultados dos cenários completos e incompletos.</em>
</p>

---

## 10. Resultado e limites

O projeto demonstra como instruções reutilizáveis e uma estrutura de acompanhamento podem auxiliar na transformação de objetivos em planos organizados.

### 🚀 Evoluções implementadas

Além dos requisitos fundamentais do desafio, o projeto incorporou melhorias sugeridas pela trilha:

- ✅ Integração do ChatGPT com o Notion por meio do plugin MCP.
- ✅ Planner simplificado, utilizando uma única base de dados.
- ✅ Habilidades organizadas individualmente no Notion.
- ✅ Disponibilização das instruções em Markdown para reutilização.
- ✅ Base demonstrativa exportada em CSV.

### ⚠️ Limites da demonstração

As demonstrações textuais disponibilizadas nesta versão foram produzidas no ChatGPT e revisadas por Dinara Ribeiro a partir dos materiais do projeto.

Os prints registram os resultados documentados no ambiente de estudo e a execução da habilidade de plano de ação no Notion.

A execução independente das demais habilidades originais não foi verificada nesta revisão.

O assistente apoia o planejamento e a tomada de decisões, mas não substitui a validação humana das informações.

---

## 11. Estrutura do repositório

```text
assistente-planner/
│
├── README.md
├── planner-exemplo.csv
│
├── habilidades/
│   ├── 01-esclarecer.md
│   ├── 02-plano.md
│   ├── 03-rotina.md
│   ├── 04-obstaculos.md
│   └── 05-revisar.md
│
└── evidencias/
    ├── demonstracao.md
    └── imagens/
        ├── acoes-cadastradas.png
        ├── habilidade.png
        └── testes.png
```

---

## 12. Autoria e créditos

| Informação | Detalhes |
| --- | --- |
| 👩‍💻 Desenvolvimento | **Dinara Ribeiro** |
| 🎓 Formação | Santander Open Academy + DIO |
| 📚 Curso | Crie seu Assistente de IA |
| 👩‍🏫 Expert | Elidiana Andrade |
| 📅 Ano | 2026 |

Projeto desenvolvido como atividade final da trilha de aprendizado, aplicando conceitos de inteligência artificial, planejamento e habilidades reutilizáveis.

---

<p align="center">
  ✨ <strong>Planejar · Organizar · Executar · Evoluir</strong> ✨
</p>

<p align="center">
  Desenvolvido por <strong>Dinara Ribeiro</strong> · 2026
</p>
