# Projeto-de-Analise-de-dados-RH-Varejo

Aqui está a documentação completa (`README.md`) pronta para você copiar e colar no repositório do seu projeto de **RH & Planejamento Orçamentário** no GitHub:

```markdown
# 📊 Análise de Dados & BI: Planejamento Orçamentário e Custos de RH (2024–2026)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Quality](https://img.shields.io/badge/Data_Quality-ETL_%26_Cleansing-0078D4?style=for-the-badge)
![People Analytics](https://img.shields.io/badge/People_Analytics-RH_%26_Or%C3%A7amento-2E7D32?style=for-the-badge)

## 📌 Contexto e Objetivo do Projeto

Este projeto simula um cenário real de **Recursos Humanos e Controladoria** de uma empresa localizada na capital de São Paulo. O objetivo é transformar uma base bruta — repleta de ruídos cadastrais, inconsistências de tipagem e anomalias financeiras — em um modelo analítico confiável para acompanhamento orçamentário (**Previsto × Realizado**) e evolução histórica de custos de remuneração entre **2024, 2025 e 2026**.

---

## ⚠️ Problemas de Qualidade Inseridos na Base Bruta

Para reproduzir os gargalos enfrentados no dia a dia por analistas de dados e planejamento, a base de origem contempla os seguintes cenários críticos:

* **Inconsistências Cadastrais e Textuais:**
  * Nomes de colaboradores com espaços desnecessários (início, meio ou fim).
  * Departamentos com variações de caixa (letras maiúsculas e minúsculas misturadas).
  * Unidades e centros de custo com divergências de escrita.
* **Integridade e Estrutura:**
  * Campos vazios (`NULL`) em atributos relevantes.
  * Registros duplicados.
  * IDs de identificação com inconsistências de padrão.
* **Datas e Tipagem:**
  * Datas registradas em múltiplos formatos diferentes.
  * Datas inválidas (inexistentes no calendário ou fora do escopo).
* **Anomalias Financeiras:**
  * Valores financeiros negativos.
  * Valores zerados indevidamente.
  * Valores numéricos armazenados como texto (ex.: `"N/A"`).

---

## 🛠️ Etapas de Tratamento e Desafios Resolvidos

O pipeline de preparação e análise foi estruturado para resolver os desafios propostos:

1. **Auditoria e Remoção de Duplicidades:** Identificação da chave única de registro e eliminação de linhas duplicadas sem perda de histórico válido.
2. **Padronização de Domínios:** Limpeza de espaços extras (`TRIM`), uniformização de caixa (`UPPER`/`PROPER`) e aplicação de tabela *De-Para* para nomes, departamentos, unidades e centros de custo.
3. **Tratamento de Valores Ausentes e Tipagem:** Conversão de textos numéricos (`"N/A"`) para valores nulos/numéricos conforme regra de negócio e preenchimento padronizado de campos vazios (`NULL`).
4. **Saneamento de Datas:** Normalização de formatos heterogêneos para o padrão `AAAA-MM-DD` e isolamento de datas inválidas em camada de auditoria.
5. **Saneamento Financeiro:** Identificação, sinalização e tratamento de valores negativos ou zerados indevidamente para evitar distorções na folha.
6. **Cálculos Orçamentários e Comparativos:**
   * Cálculo da diferença absoluta entre **Previsto e Realizado** ($\text{Realizado} - \text{Previsto}$).
   * Cálculo do percentual de variação orçamentária ($\frac{\text{Realizado} - \text{Previsto}}{\text{Previsto}}$).
   * Consolidação comparativa dos custos de remuneração entre **2024, 2025 e 2026**.

---

## 📈 Indicadores Construídos no Power BI

A camada visual foi desenvolvida com foco em leitura executiva e apoio à tomada de decisão para Gente & Gestão e Controladoria:

* **Custo Total de Remuneração (Previsto × Realizado):** Comparativo direto entre o orçamento planejado e o executado.
* **Desvio Orçamentário (R$ e %):** Monitoramento de variações absolutas e percentuais para rápida identificação de estouros ou economias.
* **Custo de Remuneração por Departamento:** Distribuição financeira por área e centro de custo.
* **Evolução Mensal da Folha de Pagamento:** Série histórica permitindo analisar sazonalidades, reajustes e comportamento dos custos ao longo de **2024, 2025 e 2026**.

---

## 📂 Estrutura Sugerida do Repositório

```text
├── 📁 data/
│   └── base_rh_sp_2024_2026.xlsx        # Base de dados com cenários de qualidade (dados fictícios)
├── 📁 scripts/
│   └── tratamento_e_regras.sql         # Scripts/consultas de limpeza, padronização e validação
├── 📁 powerbi/
│   └── dashboard_rh_orcamento.pbix     # Painel analítico desenvolvido no Power BI
├── 📁 assets/
│   └── preview_dashboard.png           # Capturas de tela do relatório
└── README.md                           # Documentação do projeto

```

---

## 🤝 Contato & Consultoria

Projeto desenvolvido pela **Starts BI** — Consultoria em Engenharia de Dados, Automação e Business Intelligence.

* 📱 **WhatsApp:** [(11) 96484-9144](https://www.google.com/search?q=https://wa.me/5511964849144)

```

Se quiser que eu ajuste o arquivo para destacar especificamente a ferramenta que você usou na limpeza (como **SQL**, **Python** ou **Power Query**), é só me dizer qual foi!

```
