# Simulador de Crédito PJ | Open Co × Wellhub

Um simulador interativo de crédito empresarial desenvolvido em parceria entre **Open Co** e **Wellhub**, destinado a academias, studios e demais parceiros da plataforma.

## 🎯 Objetivo

Permitir que parceiros Wellhub simulem operações de crédito em tempo real, explorando diferentes cenários de limite, taxa de juros, prazo e tarifa de cadastro, com cálculo transparente de PMT (parcela), CET Mensal e CET Anual.

## 📋 Funcionalidades

- **Entrada Flexível de Valores:** Digite limites quebrados (ex: R$ 750.500,50) e ajuste taxas com precisão.
- **Controle por Datas:** Defina a data de contratação e da primeira parcela para cálculos pro-rata precisos.
- **Cálculos Financeiros Precisos:**
  - PMT (Prestação Mensal) via Sistema Price
  - CET Mensal e Anual (Custo Efetivo Total)
  - Composição de custos (Principal, Tarifa, Juros)
- **Visualizações Interativas:**
  - Gráfico de rosca: Composição do custo total
  - Gráfico de linha: Evolução do saldo devedor
  - Gráfico de barras: Amortização vs. Juros por parcela
  - Gráfico de sensibilidade: CET Anual por prazo
- **Tabela de Amortização Completa:** Detalhamento mês a mês do fluxo de pagamentos
- **Exportação e Compartilhamento:** Gere PDFs ou compartilhe simulações via URL com parâmetros

## 📊 Parâmetros de Crédito

| Parâmetro | Mínimo | Máximo |
|---|---|---|
| **Limite de Crédito** | R$ 5.000,00 | R$ 10.000.000,00 |
| **Taxa de Juros a.m.** | 1,69% | 3,99% |
| **Prazo de Pagamento** | 12 meses | 28 meses |
| **Tarifa de Cadastro** | 0,00% | 4,99% |

## 🚀 Como Usar

1. Acesse o simulador em seu navegador
2. Preencha os parâmetros de crédito desejados
3. Ajuste as datas de contratação e primeira parcela
4. Visualize os resultados em tempo real
5. Exporte como PDF ou compartilhe o link

## 🏗️ Tecnologia

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Gráficos:** Chart.js 4.4.0
- **Hospedagem:** GitHub Pages
- **Fonte:** Inter (Google Fonts)

## 📝 Fórmulas Utilizadas

### PMT (Prestação Mensal)
```
Saldo Ajustado = Total Financiado × (1 + taxa)^(dias_fracao_mes)
PMT = Saldo Ajustado × taxa / [1 - (1 + taxa)^(-prazo)]
```

### CET (Custo Efetivo Total)
Calculado via TIR (Taxa Interna de Retorno) do fluxo de caixa:
- t=0: Cliente recebe o limite
- t=dias_fracao_mes até t=dias_fracao_mes+prazo: Cliente paga PMT

### CET Anual
```
CET Anual = (1 + CET Mensal)^12 - 1
```

## 📄 Regulamentação

- **CET:** Conforme Resolução CMN nº 3.517/2007
- **IOF:** Não aplicável nesta simulação
- **Observação:** Os valores são estimativas para fins de simulação. Sujeito a análise de crédito.

## 👥 Público-Alvo

- Academias parceiras Wellhub
- Studios de fitness e wellness
- Demais estabelecimentos parceiros da plataforma

## 📞 Contato

Para dúvidas ou sugestões, entre em contato com a equipe Open Co ou Wellhub.

---

**Open Co × Wellhub** — Crédito para Empresas  
Desenvolvido com ❤️ para parceiros
