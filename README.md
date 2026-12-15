# Workshop: QA na Era da IA — Machine Learning e Testes Automatizados de LLMs

Material oficial da turma de **Teste de Software (FAP)** — **8 horas (3 encontros)**, 100% gratuito no **Google Colab** (sem necessidade de cartão de crédito ou instalação local).

## Acessos Diretos

* **Apresentação de Slides (Online):** [https://alisonmelo.github.io/workshop-ia-qa-fap/](https://alisonmelo.github.io/workshop-ia-qa-fap/)
* **Dia 1 — ML para QA (Dados, Scikit-learn e Métricas):** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Dia1_ML_para_QA_Dados_e_Metricas.ipynb)
* **Dia 2 — Testando LLMs e Construindo um RAG de QA:** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Dia2_Testando_LLMs_e_RAG_de_QA.ipynb)
* **Dia 3 — Avaliação Automatizada, Agente Juiz e Relatório HTML:** [Abrir no Google Colab](https://colab.research.google.com/github/alisonmelo/workshop-ia-qa-fap/blob/main/notebooks/Dia3_Avaliacao_RAG_Agente_Juiz_e_Relatorio.ipynb)

---

## Cronograma do Workshop (8 horas)

| Encontro | Carga | Foco Prático |
|---|---|---|
| **Dia 1** | 2h30 | Revisão rápida Python/Pandas (TS para Python), limpeza de dataset real de defeitos, classificador de risco com `scikit-learn` e Matriz de Confusão sob a ótica de QA (100% offline no Colab). |
| **Dia 2** | 2h30 | Testes exploratórios em LLMs (alucinação e Prompt Injection), embeddings locais gratuitos (`all-MiniLM-L6-v2`) e construção de um RAG sobre regras e casos de teste. |
| **Dia 3** | 3h00 | Suíte automatizada de testes de LLM (Golden Dataset com 7+ cenários), similaridade semântica, consistência, Agente Juiz (`LLM-as-a-Judge`), regressão V1 vs. V2 e relatório HTML. |

---

## Como usar os notebooks no Google Colab

1. Clique no link **"Abrir no Google Colab"** do dia correspondente acima.
2. Antes de editar qualquer célula, clique em **Arquivo -> Salvar uma cópia no Drive** para garantir que suas alterações fiquem salvas na sua conta Google.
3. **Dia 1:** Não precisa de nenhuma chave de API. Basta executar célula por célula (`Shift + Enter`).
4. **Dias 2 e 3 (100% gratuito):**
   * Acesse `https://aistudio.google.com` com sua conta Google pessoal (sem cartão de crédito) e clique em **Get API key -> Create API key**.
   * No menu lateral esquerdo do Google Colab, abra o ícone de **Chave (Secrets)**, crie `GEMINI_API_KEY`, cole sua chave e ative **Notebook access**.
   * Caso sua conta institucional bloqueie o AI Studio, os notebooks também aceitam chave gratuita da **Groq** (`GROQ_API_KEY`) ou o modo `offline` embutido (`PROVIDER = "offline"`).

---

## Entregas Esperadas

* **Dia 1:** Notebook executado com a análise escrita final (tipo de problema, confiabilidade e análise de Falso Positivo vs. Falso Negativo).
* **Dia 2:** RAG funcionando com consultas válidas da documentação e teste de pergunta fora do escopo.
* **Dia 3:** Suíte automatizada com pelo menos 5 cenários avaliados, tabela `tabela_avaliacao_rag.csv` e relatório visual `relatorio_eval_llm.html`.
