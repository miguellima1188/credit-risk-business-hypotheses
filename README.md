# 🏦 Credit Risk Prediction (End-to-End)

> **Status do Projeto:** 🚧 Semana 3 (Análise de Hipóteses & Feature Engineering Avançado)
> **Performance Atual:** Recall > 80% | Precision 36% (Threshold 0.1)

## 1. Contexto de Negócio
Uma Fintech de empréstimos pessoais busca automatizar a concessão de crédito para reduzir a inadimplência, substituindo a análise manual inconsistente.

* **Dor do Cliente:** Aumento recente na taxa de default.
* **Objetivo Técnico:** Maximizar a detecção de inadimplentes (**Recall**), aceitando uma taxa controlada de falsos positivos para não travar a operação comercial.
* **Métrica de Sucesso:** Redução do prejuízo financeiro (R$ perdido em defaults - R$ recuperado em juros).

---

## 2. Dados e Features
O dataset contém 10.000 registros sintéticos simulando o cenário real.

### Dicionário de Dados
| Variável | Tipo | Descrição |
| :--- | :--- | :--- |
| `idade` | Numérica | Idade do solicitante (18-70 anos). |
| `renda` | Numérica | Renda anual declarada. |
| `valor_emprestimo` | Numérica | Montante solicitado. |
| `score_externo` | Numérica | Pontuação de bureau (300-850). |
| `inadimplente` | **Target** | 1 = Default (Calote), 0 = Pagou. |

### Engenharia de Features (Evolução)
* **V2 (Semana 2):** `razao_divida_renda` (Valor / Renda). Mede o comprometimento financeiro.
* **V3 (Semana 3):**
    * `blindagem_renda`: Flag indicando clientes com Score Baixo mas Renda Alta (Hipótese de proteção).
    * `jovem_alavancado`: Jovens (<30) com empréstimos no terço superior de valor.
    * `senior_alavancado`: Idosos (>50) com empréstimos no terço superior de valor.

---

## 3. Metodologia Evolutiva

### 🔹 Semana 1: Baseline
* **Modelo:** Regressão Logística (Raw Data).
* **Resultado:** Recall de 34%. Inaceitável para o negócio (deixava passar 66% dos riscos).
* **Diagnóstico:** Problemas de escala e falta de não-linearidade.

### 🔹 Semana 2: Refinamento Técnico
* **Ações:** Aplicação de `StandardScaler` e criação da feature `razao_divida_renda`.
* **Ajuste de Decisão:** Alteração do Threshold de 0.5 para **0.1** para priorizar Recall.
* **Resultado:** Recall saltou para >80%, mas Precision caiu para 34%. O modelo tornou-se seguro (estanca prejuízo), mas conservador demais (nega muitos bons clientes).

### 🔹 Semana 3: Hipóteses de Negócio (Atual)
Focamos em recuperar bons clientes (aumentar Precision) investigando subgrupos.

**Hipóteses Testadas e Validadas:**
1.  **"Renda blinda Score Baixo?"**
    * *Evidência:* Heatmaps mostraram que clientes com Score < 500, mas Renda Alta, têm inadimplência significativamente menor.
2.  **"Extremos de idade são mais sensíveis à dívida?"**
    * *Evidência:* Jovens e Seniors sofrem mais com empréstimos altos do que adultos de meia-idade (30-50).

**Implementação V3:**
Incorporamos features de interação (`blindagem_renda`, etc.) na Regressão Logística.

---

## 4. Resultados Comparativos

Os testes foram realizados na base de teste (30% do dataset), utilizando Threshold otimizado de **0.1**.

| Versão | Modelo | Recall (Inadimplentes) | Precision | Impacto no Negócio |
| :--- | :--- | :---: | :---: | :--- |
| **V1** | Log. Reg (Raw) | 34% | 48% | ❌ Alto Prejuízo (Deixa passar riscos). |
| **V2** | Log. Reg (Scaled + Ratio) | **83%** | 34% | ✅ Seguro, mas perde receita negando bons clientes. |
| **V3** | **Log. Reg (Interações)** | **83%** | **36%** | 🔄 Melhoria marginal (+2 p.p.). Recuperamos parte da receita perdida. |

### 📊 Análise Crítica da Semana 3
A introdução de features de interação trouxe um ganho de **2 pontos percentuais na Precision**.
* **O que isso significa?** Em uma carteira de milhares de clientes, aprovar 2% a mais de bons pagadores (que antes eram negados) gera um impacto relevante na receita de juros.
* **Limitação:** O ganho foi marginal. Isso indica que a **Regressão Logística** está atingindo seu limite. Tentar modelar relações complexas (não-lineares) criando features manuais "na mão" é ineficiente e gera multicolinearidade.

---

## 5. Próximos Passos (Roadmap Semana 4)

Para romper a barreira dos 36% de Precision sem sacrificar o Recall, precisamos mudar a abordagem de modelagem.

* **Migração para Modelos de Árvore:** Testar *Random Forest* e *Gradient Boosting* (XGBoost/LightGBM), que detectam interações não-lineares automaticamente.
* **Feature Selection:** Limpar a redundância criada pelas features manuais.
* **Benchmarking:** Comparar se a complexidade dos modelos de árvore se justifica frente ao ganho de performance.