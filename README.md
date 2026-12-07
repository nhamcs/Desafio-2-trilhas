# Análise Exploratória de Dados — Loja de Roupas Online (Grande São Luís)

Projeto completo de Análise Exploratória de Dados (EDA) e Teste de Hipótese em Python sobre pedidos de uma loja de roupas online atuando na **Grande São Luís (MA)** entre **agosto e outubro de 2026**.

**Integrantes:** `[Marcos Davi Taveira de Sousaa]`

---

## 1. A Base Escolhida e Relevância
- **Arquivo:** `dados/loja_roupas_online.csv` (`428` linhas brutas; `418` pedidos válidos após limpeza).
- **Relevância:** Permite avaliar o desempenho dos canais digitais (`Instagram`, `Site`, `WhatsApp`), a evolução mensal de vendas e o impacto real do uso de cupons de desconto no valor gasto por pedido.

## 2. Perguntas de Negócio Investigadas
1. **Qual canal vende mais?** — Comparação de volume de pedidos, faturamento total, ticket médio e avaliação entre Instagram, Site e WhatsApp.
2. **Em que mês a loja vendeu mais?** — Evolução mensal de agosto a outubro de 2026 em pedidos, receita e ticket médio.
3. **Quem usa cupom gasta mais por pedido?** — Comparação descritiva, visual e **Teste de Hipótese** formal entre pedidos com e sem cupom.

## 3. Preparação e Limpeza dos Dados
- Remoção de **8 registros duplicados** exatos (`428` $\rightarrow$ `420` pedidos únicos).
- Conversão segura de `data_pedido` para `datetime`, tratando a mistura de formatos brasileiros (`DD/MM/AAAA`) e ISO (`AAAA-MM-DD`).
- Padronização de grafias em `canal` (`instagram`, `Whatsapp`), `cidade` (`Sao Luis`, `S. J. de Ribamar`) e `usou_cupom` (`nao`, `sim`).
- Preservação dos **42 valores ausentes** em `avaliacao` (sem imputação artificial).
- Remoção documentada de **2 outliers extremos** em `valor_total` (`id_pedido` 93 e 178, com valores de R$ 29.085,00 e R$ 4.457,00 por provável erro de digitação sem separador decimal), resultando em **418 pedidos válidos**.

## 4. Principais Resultados e Conclusões
- **Canais:** O **Instagram** lidera em volume (**180 pedidos; 43,06%**) e receita (**R$ 31.009,08; 42,21%**), seguido pelo **Site** (149 pedidos; R$ 25.508,99). Já o **WhatsApp** apresenta o maior **ticket médio (R$ 190,44)** e a maior **avaliação média (4,21)**.  
  *Decisão:* Usar o Instagram como motor de aquisição e direcionar atendimentos consultivos/kits de maior valor para o WhatsApp.
- **Meses:** **Setembro/2026** liderou em quantidade de pedidos (**143**), enquanto **Outubro/2026** liderou em faturamento (**R$ 24.871,42**) pelo aumento do ticket médio para **R$ 185,61**.  
  *Decisão:* Replicar os gatilhos de aumento de ticket de outubro nas campanhas de maior volume.
- **Teste de Hipótese (Cupom vs. Valor Total):**
  - **Com cupom (`Sim`, n=136):** média **R$ 192,29** (mediana **R$ 180,21**).
  - **Sem cupom (`Não`, n=282):** média **R$ 167,79** (mediana **R$ 164,29**).
  - **Resultado ($\alpha = 0{,}05$):** Shapiro-Wilk rejeitou normalidade ($p < 0{,}001$) e Levene apontou variâncias heterogêneas ($p = 0{,}0177$). Pelo teste não-paramétrico **U de Mann-Whitney** ($U = 21.639{,}0$; **$p = 0{,}0333$**) — corroborado pelo **Teste t de Welch** ($t = 2{,}3466$; **$p = 0{,}0198$**) — **rejeitamos $H_0$**. A diferença é estatisticamente significativa.  
  *Decisão:* Manter cupons condicionados a um **valor mínimo de pedido** (ex.: R$ 180,00) para preservar margem.

## 5. Limitações e Reflexão
- **Limitações:** Janela de apenas 3 meses (sem sazonalidade anual), ausência de custos/margem líquida, ausência de categoria das peças e de ID de cliente recorrente.
- **Python vs. Planilhas:** O fluxo em Python garantiu reprodutibilidade sem alterar o CSV original, padronização programática de datas/textos, agrupamentos multidimensionais rápidos e testes estatísticos rigorosos integrados aos gráficos.

## 6. Estrutura do Repositório e Execução
```text
.
├── dados/
│   └── loja_roupas_online.csv   # Base original (não alterada)
├── analise.ipynb                # Notebook completo executado
├── README.md                    # Resumo executivo e instruções
└── .gitignore                   # Arquivos e caches ignorados
```

Para reproduzir a execução completa do notebook:
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter nbconvert
jupyter nbconvert --to notebook --execute --inplace analise.ipynb
```
