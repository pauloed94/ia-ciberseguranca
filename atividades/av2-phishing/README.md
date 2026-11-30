# AV2 · Robustez de um detector de phishing

**Dupla:** Paulo Eduardo e André Coelho
**Disciplina:** IA para Cibersegurança · CESAR School

Aplicamos um ataque de evasão ao Random Forest desenvolvido na AV1, que classifica sites como phishing ou legítimos usando a base [UCI Phishing Websites](https://doi.org/10.24432/C51W2X). O ataque é uma busca discreta inspirada em [Kantchelian, Tygar e Joseph (ICML 2016)](https://proceedings.mlr.press/v48/kantchelian16.html). Ela procura o menor número de campos que, alterados, fazem um phishing detectado passar a ser classificado como legítimo.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [AV2_Relatorio_PauloEduardo_AndreCoelho.pdf](AV2_Relatorio_PauloEduardo_AndreCoelho.pdf) | Relatório da AV2: identificação, descrição do ataque, metodologia, resultados antes e depois, avaliação e referências. |
| [Notebook AV2 - Paulo Eduardo e André Coelho.ipynb](<Notebook AV2 - Paulo Eduardo e André Coelho.ipynb>) | Código do ataque, já executado, com todas as saídas. |

## Como reproduzir

1. Abra o notebook no Google Colab.
2. Execute todas as células em ordem. A primeira instala o `ucimlrepo`, que baixa a base da UCI.
3. A execução registrada no notebook usou scikit-learn 1.6.1 e semente 33. A versão em uso aparece na saída da primeira célula.

## Resultados principais

Os números abaixo vêm da execução registrada no notebook.

| | Cenário A (30 campos) | Cenário B (9 campos fixos) |
|---|---|---|
| Evasões nos mesmos 200 phishings | 200 (100%) | 43 (21,5%) |
| Revocação no teste completo | 96,19% → 82,59% | 96,19% → 93,27% |
