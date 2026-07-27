# 🎯 Desafio de Prompt Engineering: Insights de Feedbacks Bancários (DIO)

Este repositório contém a resolução do desafio criativo da DIO para a construção de prompts focados em extração de insights de clientes bancários.

---

## 🧱 Passo 1: Definição da Intenção
* **O que analisar:** Feedbacks de clientes sobre transações Pix, Cartão de Crédito e Suporte via Chat.
* **Público-alvo:** Liderança de Operações e Equipes de Produto.
* **Finalidade:** Definir prioridades do roadmap do próximo trimestre para redução de chamados e cancelamentos.
* **Entregável:** Resumo executivo, tabela estruturada de problemas/ações e top 3 prioridades.
* **Critério de Qualidade:** Clareza, objetividade, foco em ações práticas e embasamento 100% real nos dados fornecidos.

---

## 🧱 Passo 2: Contexto e Restrições
* **Contexto:** Análise de experiência do usuário nos canais digitais de um banco.
* **Dados disponíveis:** Data, Canal, Produto, Texto do Feedback e Nota (1 a 5).
* **Critérios de Análise:** Categorização por tema, sentimento, urgência e impacto.
* **Restrições:** 
  * Não inventar dados ou suposições.
  * Mascarar qualquer Dado Pessoal Identificável (PII).
  * Indicar quando os dados forem insuficientes.
  * Manter tom executivo e direto.

---

## 🧱 Passo 3: Prompt Final Refinado

> **Prompt:**
> 
> Atue como um Analista Sênior de Experiência do Cliente (CX) e Inteligência de Negócios em um banco digital.
>
> Sua tarefa é analisar feedbacks de clientes focados em Pix, Cartão de Crédito e Atendimento via Chat para identificar gargalos operacionais, sentimento do usuário e oportunidades de melhoria contínua.
>
> **Contexto:** Os resultados desta análise serão apresentados para a liderança de Operações e Produto para orientar as prioridades do próximo trimestre, visando reduzir a taxa de churn e diminuir chamados no suporte.
>
> **Dados disponíveis:** Uma base contendo Data do comentário, Canal de origem (App, Reclame Aqui, Chat), Categoria do Produto, Texto do Feedback e Nota de Satisfação (NPS de 1 a 5).
>
> **Instruções de análise:**
> 1. Classifique os feedbacks por Tema Principal, Sentimento (Positivo, Neutro, Negativo) e Nível de Urgência (Baixo, Médio, Alto).
> 2. Identifique os padrões de falhas mais críticos e os elogios recorrentes.
> 3. Extraia citações diretas (sem identificar o cliente) como evidências dos problemas apontados.
> 4. Sugira pelo menos 3 ações práticas e acionáveis para a equipe de produto/atendimento.
>
> **Formato da resposta:** 
> - Um Resumo Executivo em até 4 linhas.
> - Uma Tabela comparativa com as colunas: `| Tema | Sentimento | Nível de Urgência | Trecho do Feedback (Evidência) | Ação Recomendada |`.
> - Uma Lista Final com as 3 Principais Prioridades para o próximo trimestre.
>
> **Restrições:**
> - Baseie-se estritamente nos dados fornecidos; não assuma ou invente dados, causas ou métricas.
> - Omitir ou mascarar qualquer dado pessoal identificável (PII) existente na base.
> - Se os dados forem insuficientes para validar uma hipótese, sinalize explicitamente como "Dados Insuficientes".
> - Utilize uma linguagem executiva, direta e focada em resolução de problemas.
