# Metodologia de predição de evasão (dados sintéticos)

[English](README.md)

Um notebook que percorre a metodologia de um estudo de predição antecipada de evasão em educação profissional a distância, de ponta a ponta e
reproduzível: divisão temporal, XGBoost, calibração isotônica, explicações com SHAP, limiares de decisão por curso e as limitações.

> **Os dados deste repositório são sintéticos.** Foram gerados pelo próprio notebook para imitar a estrutura do problema (tipos de variáveis, uma janela de
> observação, cerca de 20% de evasão). Não contêm nenhum dado de aluno, curso, polo ou instituição reais, nem qualquer valor do estudo original. Os resultados
> obtidos aqui são um artefato do gerador e **não devem ser comparados com os resultados publicados.**

## Estudo publicado

DOI: [10.55777/wsaz7e52](https://doi.org/10.55777/wsaz7e52)

Reportado no artigo: AUC de 0,570 na janela de 90 dias (intervalo de 95% de 0,533 a 0,607), em 4.598 matrículas.

Citação: _[autores, título, veículo e ano a completar com a versão publicada]_. DOI: 10.55777/wsaz7e52.

## O que o notebook mostra

1. Uma coorte sintética e variáveis construídas só com dados até um corte (janela de 90 dias), com checagem de vazamento.
2. Divisão temporal: matrículas anteriores treinam, posteriores testam; o período de treino é dividido de novo por tempo para calibrar e escolher limiares.
3. Referências (constante, regressão logística) e XGBoost, com intervalos de 95% por bootstrap para o AUC e a estatística KS.
4. Calibração isotônica ajustada em uma fatia separada, com Brier e curva de confiabilidade, reportadas mesmo quando não ajudam.
5. SHAP: importância global, direção dos efeitos e uma explicação individual.
6. Limiares por curso sob teto de capacidade, comparados a um limiar global, com intervalo para a diferença.
7. Limitações do notebook e desse tipo de estudo.

O notebook está salvo com as saídas e executa do início ao fim sem erros.

## Como executar

```bash
python -m venv .venv
.venv/Scripts/activate        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace metodologia_evasao.ipynb
```

Tudo usa semente fixa (`SEED = 42`); as mesmas versões das bibliotecas reproduzem os mesmos números.

## Status

Demonstração metodológica. O código do sistema original e seus dados não fazem parte deste repositório.
