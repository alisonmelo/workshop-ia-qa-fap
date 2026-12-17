# Workshop: QA na Era da IA (Machine Learning e Testes Automatizados de LLMs)

Material oficial da turma de **Teste de Software (FAP)**: **9 horas (3 encontros de 3h00)**, 100% gratuito no **Google Colab** (sem necessidade de cartao de credito ou instalacao local).

## Acessos Diretos

* **Apresentacao de Slides (Online):** [https://alisonmelo.github.io/workshop-ia-qa-fap/](https://alisonmelo.github.io/workshop-ia-qa-fap/)
* **Dia 1: ML para QA (Dados, Scikit-learn e Metricas):** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Dia1_ML_para_QA_Dados_e_Metricas.ipynb)
* **Dia 2: Testando LLMs e Construindo um RAG de QA:** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Dia2_Testando_LLMs_e_RAG_de_QA.ipynb)
* **Dia 3: Avaliacao Automatizada, Agente Juiz, Relatorio HTML e Teste Caixa-Preta:** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Dia3_Avaliacao_RAG_Agente_Juiz_e_Relatorio.ipynb)
* **Servidor Bot Externo (Instrutor / Demo Caixa-Preta do Dia 3):** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Servidor_Bot_Externo_Professor.ipynb)

---

## Cronograma do Workshop (9 horas)

| Encontro | Carga | Foco Pratico |
|---|---|---|
| **Dia 1** | 3h00 | Revisao rapida Python/Pandas (TS para Python), limpeza de dataset real de defeitos, classificador de risco com `scikit-learn` e Matriz de Confusao sob a otica de QA (100% offline no Colab). |
| **Dia 2** | 3h00 | Testes exploratorios em LLMs (alucinacao e Prompt Injection), embeddings locais gratuitos (`all-MiniLM-L6-v2`) e construcao de um RAG sobre regras e casos de teste. |
| **Dia 3** | 3h00 | Suite automatizada de testes de LLM (Golden Dataset com 7+ cenarios), similaridade semantica, consistencia, Agente Juiz (`LLM-as-a-Judge`), regressao V1 vs. V2, relatorio HTML e **Teste Caixa-Preta em chatbot externo via API HTTP**. |

---

## Como usar os notebooks no Google Colab

1. Clique no link **"Abrir no Google Colab"** do dia correspondente acima.
2. Antes de editar qualquer celula, clique em **Arquivo -> Salvar uma copia no Drive** para garantir que suas alteracoes fiquem salvas na sua conta Google.
3. **Dia 1:** Nao precisa de nenhuma chave de API. Basta executar celula por celula (`Shift + Enter`).
4. **Dias 2 e 3 (100% gratuito):**
   * **Padrao recomendado (Groq Free):** Acesse `https://console.groq.com/keys`, crie sua conta gratuita e gere uma chave de API (`GROQ_API_KEY`). No menu lateral esquerdo do Google Colab, abra o icone de **Chave (Secrets)**, crie `GROQ_API_KEY`, cole sua chave e ative **Notebook access** (ou cole a chave no campo exibido ao executar a Celula 2).
   * **Alternativa Google AI Studio (Gemini Free):** Acesse `https://aistudio.google.com` com sua conta Google pessoal (sem cartao de credito), clique em **Get API key -> Create API key**, salve nos Secrets do Colab como `GEMINI_API_KEY` e mude `PROVIDER = "gemini"` na Celula 2.
   * **Modo Offline:** Caso nao queira usar chave externa ou ocorra bloqueio na rede, deixe `PROVIDER = "offline"` (ou aperte Enter quando a Celula 2 pedir a chave) para rodar com o simulador didatico embutido.

---

## Entregas Esperadas

* **Dia 1:** Notebook executado com a analise escrita final (tipo de problema, confiabilidade e analise de Falso Positivo vs. Falso Negativo).
* **Dia 2:** RAG funcionando com consultas validas da documentacao e teste de pergunta fora do escopo.
* **Dia 3:** Suite automatizada com pelo menos 5 cenarios avaliados, tabela `tabela_avaliacao_rag.csv`, relatorio visual `relatorio_eval_llm.html` e execucao do teste caixa-preta contra o chatbot externo via API.
