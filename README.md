# Detecção de Fraude em Compras Online

Análise exploratória de 150 mil compras online para entender o que diferencia uma compra fraudulenta de uma legítima.

## Contexto

Fraudes em compras online geram prejuízo direto para as lojas, com estornos e produtos perdidos. A loja já usa um modelo que dá um score de fraude para cada compra, mas ele ainda confunde muitas compras legítimas com fraudes.

Este projeto investiga os dados das compras para responder: **o que muda entre compras legítimas e fraudes?**

## Dados

- [Origem dos dados]
- Compras de 08/03/2020 a 21/04/2020, vindas de três arquivos: `compras_marco.xlsx` e `compras_abril.csv` (as compras) e `documentos.json` (entrega de documentos), ligados pela coluna `id_compra`
- 150.000 compras, depois da remoção de 250 linhas duplicadas
- 5% das compras são fraude, ou seja, 7.500 fraudes e 142.500 compras legítimas (base desbalanceada)

Depois da limpeza, os dados foram separados em duas bases, ligadas pela coluna `id_compra`:

| Base | Conteúdo |
|---|---|
| `dados_compra.csv` | data, hora, dia da semana, valor, produto, categoria, país (original e agrupado), documentos entregues e a marcação de fraude |
| `fraudes_scores.csv` | os 10 scores de fraude, o score do modelo atual e a marcação de fraude |

## Estrutura do projeto

```text
capstone-fraude/
├── 0.docs-aulas/
├── 1.data/
│   ├── 1.raw/                          # dados originais
│   │   ├── compras_marco.xlsx
│   │   ├── compras_abril.csv
│   │   └── documentos.json
│   └── 2.processed/                    # dados unificados, limpos e separados
│       ├── compras_unificado.csv
│       ├── df_unificado.csv
│       ├── dados_compra.csv
│       └── fraudes_scores.csv
├── 2.notebooks/
│   ├── 01-carregamento.ipynb
│   ├── 02-limpeza_dados.ipynb          # limpeza passo a passo
│   ├── limpeza_dados_gi.ipynb          # limpeza consolidada: gera df_unificado, dados_compra e fraudes_scores
│   ├── 03-analise-univariada.ipynb
│   ├── 04-analise_bivariada.ipynb
│   └── 05-analise_varios_graficos.ipynb
├── 3.reports/
├── src/
├── imagens/                            # gráficos usados neste README
├── pyproject.toml
└── uv.lock
```

## Etapas

### 1. Carregamento

O notebook `01-carregamento.ipynb` lê as compras de março (Excel) e de abril (CSV, com separador `;` e decimal `,`) e o arquivo de documentos (JSON), cujas colunas foram renomeadas (`idCompra` virou `id_compra`, `doc1` virou `entrega_doc_1`, e assim por diante). As compras dos dois meses foram empilhadas (150.250 linhas) e unidas aos documentos pela coluna `id_compra`. O resultado foi salvo em `compras_unificado.csv`.

### 2. Limpeza e preparação

A limpeza foi feita passo a passo no `02-limpeza_dados.ipynb` e consolidada no `limpeza_dados_gi.ipynb`, que gera os arquivos finais.

| Problema | Decisão |
|---|---|
| 250 linhas duplicadas | removidas, mantendo a primeira ocorrência |
| Data lida como texto | convertida para data |
| País ausente em 194 compras | preenchido com "Desconhecido" |
| Scores com até 8,66% de ausentes | preenchidos com a mediana de cada score |
| Documento 2 ausente em 72,57% das compras | preenchidos como não entregue |
| Documentos em formatos diferentes (`1`/`0` e `Y`/`N`) | padronizados para `1`/`0` |

Também foram criadas novas colunas: países agrupados (BR e AR ficam separados, pois têm mais de 10 mil compras cada, e os demais entram em "Outros"), hora da compra e dia da semana.

Ao final, a base tem 150.000 linhas, 24 colunas e nenhum valor nulo. Ela foi salva em `df_unificado.csv` e separada nas duas bases descritas acima.

### 3. Análise univariada

Distribuição de cada variável. O valor das compras é assimétrico: a mediana é de $ 20,61 e a média, de $ 43,52, puxada por poucas compras muito caras (a maior chega a $ 3.696,35). Foram usados histogramas (inclusive em escala log), boxplots e violinos para o valor, além de gráficos de barras para a proporção de fraudes e o número de compras por país.

### 4. Análise bivariada

Comparação de cada variável entre compras legítimas e fraudes: valor da compra, dia da semana e hora, entrega de cada documento e correlação entre os scores.

### 5. Gráficos finais

Os principais gráficos foram refeitos com um padrão visual único (cores, tamanhos e números no formato brasileiro), cada um em Matplotlib, Seaborn e Plotly: barras, linhas, dispersão, mapa de calor de correlação, boxplot, violino, histograma e pizza.

## Principais descobertas

**1. Quem não entrega o documento 1 frauda muito mais:** 16,1% de fraude, contra 3,8% de quem entrega. O documento 3 segue o mesmo caminho (7,6% contra 2,9%), mas o documento 2 não mostra esse padrão.

![Taxa de fraude por entrega de documento](imagens/taxa_fraude_documento.png)

**2. O Brasil tem a maior taxa de fraude:** 5,5%, contra 3,7% da Argentina e 2,5% dos outros países. O Brasil também concentra 74,4% das compras.

**3. A madrugada concentra as maiores taxas de fraude:** em seis dos sete dias da semana, o pico de fraude passa de 15% entre 0h e 5h, e chega a 27,4% às 3h de sexta-feira, contra uma média geral de 5%. Nos horários comerciais, a taxa fica perto da média.

![Taxa de fraude por dia e hora](imagens/fraude_dia_hora.png)

**4. As fraudes custam um pouco mais**, com mediana de $ 25,87 contra $ 20,18 (média de $ 72,97 contra $ 41,97), mas com bastante sobreposição.

![Valor da compra por classe](imagens/valor_por_classe.png)

**5. Nenhum score sozinho explica a fraude:** a maior correlação com a fraude, a do score do modelo atual, é de apenas 0,17 (correlação de Pearson). A fraude aparece na combinação de vários sinais. Os scores 4 e 10 são os mais parecidos entre si (correlação de 0,59).

**6. O score do modelo atual separa em parte, mas não totalmente:** em uma amostra com 5.000 fraudes e 5.000 compras legítimas, cerca de 58% das fraudes têm score a partir de 80, contra cerca de 17% das legítimas. Essas compras legítimas com score alto são os falsos alarmes do modelo.

![Distribuição do score do modelo](imagens/score_modelo_histograma.png)

## Como executar

Pré-requisito: ter o [uv](https://docs.astral.sh/uv/) instalado.

```bash
git clone [link do repositório]
cd capstone-fraude
uv sync
```

O `uv sync` instala todas as bibliotecas nas versões usadas no projeto. Depois, abra os notebooks da pasta `2.notebooks/` na ordem: `01-carregamento`, `limpeza_dados_gi` (o `02-limpeza_dados` mostra a mesma limpeza passo a passo), `03`, `04` e `05`. Execute cada notebook de cima para baixo.

## Próximos passos

- [ ] Treinar um modelo de classificação usando as variáveis mais promissoras
- [ ] Comparar o novo modelo com o score do modelo atual

## Tecnologias

Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, openpyxl (leitura do Excel) e uv.

## Autor

[Gisela Marcon] · [LinkedIn] · [GitHub]
