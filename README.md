# Miniguia de Estudos: IA Generativa e Automação de Workflows 🚀

Este repositório foi criado para o desafio prático da **DIO (Digital Innovation One)**, utilizando o **NotebookLM** da Google para criar um caderno temático inteligente e organizar o conhecimento de forma ativa.

## 🎯 Contexto e Objetivos
O objetivo deste projeto é explorar como a Inteligência Artificial Generativa pode ser aplicada para otimizar processos de automação e produtividade no dia a dia técnico. Através da curadoria de fontes especializadas, o foco foi entender a transição do trabalho manual para o assistido por IA.

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM e garantir a qualidade das respostas, utilizei as seguintes fontes:
1. **Google Cloud Guide:** "Introduction to Generative AI" (Conceitos básicos e arquitetura).
2. **IBM Technology:** "Prompt Engineering Best Practices" (Estratégias de escrita de comandos).
3. **Documentação n8n/LangChain:** (Exemplos práticos de integração de IA em fluxos de trabalho).
4. **Artigo Técnico:** "The Future of AI-Driven Automation" (Tendências e mercado).

## 🧠 Engenharia de Prompts e "Cicatrizes"

### O Processo de Refinamento
Durante a interação com a IA, documentei a evolução dos comandos para obter resultados mais precisos:

* **Tentativa 1 (Prompt Simples):** *"O que é IA Generativa?"* * **Resultado:** Resposta genérica e enciclopédica.
* **Tentativa 2 (Contextualizado):** *"Como a IA Generativa ajuda um desenvolvedor no dia a dia?"*
    * **Resultado:** Melhorou, mas ainda faltava foco em automação.
* **Prompt de Ouro (Refinado):** *"Atue como um Arquiteto de Soluções. Com base nos documentos fornecidos, crie um passo a passo para integrar um LLM em um fluxo de atendimento automático, listando possíveis pontos de falha."*

### Cicatrizes (Troubleshooting)
* **Desafio:** A IA tentava usar informações gerais da internet em vez de focar apenas nos meus PDFs.
* **Solução:** Adicionei a restrição *"Responda estritamente com base nas fontes fornecidas"* para evitar alucinações e manter a fidelidade técnica.

## 📖 Miniguia de Estudo (Entrega Final)

### Resumos Estruturados
* **Fundamentos:** IA Generativa utiliza modelos de probabilidade para prever o próximo token em uma sequência, permitindo criação de conteúdo original.
* **Aplicação em Automação:** O uso de agentes de IA permite que sistemas tomem decisões simples baseadas em contexto, em vez de seguirem apenas regras rígidas de "se-então".

### 📒 Glossário de Conceitos
* **LLM (Large Language Model):** Modelos de linguagem treinados em escala massiva.
* **RAG (Retrieval-Augmented Generation):** Técnica de fornecer dados externos para a IA consultar antes de responder (o que o NotebookLM faz).
* **Token:** A menor unidade de texto processada por um modelo de IA.
* **Zero-Shot:** Pedir uma tarefa à IA sem dar exemplos prévios.

### 🛠️ Prompts Reutilizáveis
* `"Analise o documento X e extraia todos os requisitos técnicos em formato de checklist."`
* `"Crie um glossário de termos técnicos presentes nestas fontes, com definições de no máximo 20 palavras."`
* `"Explique o conceito de [TERMO] comparando-o com uma situação do cotidiano para facilitar o entendimento."`

---
🎨 Projeto desenvolvido para fins educacionais na plataforma [DIO](https://www.dio.me).
