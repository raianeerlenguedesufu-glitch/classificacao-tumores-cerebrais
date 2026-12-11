# Classificação de Tumores Cerebrais em Imagens de Ressonância Magnética Guiada por Segmentação

**Autora:** Raiane Erlen Pereira Guedes  
**Instituição:** Universidade Federal de Uberlândia (UFU)  
**Projeto Final — LIPAI**

## 1. Objetivo

Investigar se a utilização de regiões de interesse identificadas por modelos de segmentação melhora o desempenho da classificação de imagens de ressonância magnética em comparação com a utilização de imagens completas.

## 2. Conjunto de dados

Foi utilizado o BRISC 2025, versão 3, considerando quatro classes:

- Glioma;
- Meningioma;
- Tumor hipofisário;
- Sem tumor.

O conjunto experimental contém 5.991 imagens, distribuídas em 4.241 imagens de treinamento, 750 de validação e 1.000 de teste.

A divisão dos dados foi mantida fixa nas três etapas experimentais e registrada no arquivo `splits.csv`.

Dataset: https://doi.org/10.17632/c7dj4pwhcv.3

## 3. Organização do projeto

| Arquivo | Descrição |
|---|---|
| Etapa_01_Classificacao.ipynb | Classificação com imagens completas utilizando ConvNeXt-Atto. |
| Etapa_02_Segmentacao.ipynb | Segmentação semântica utilizando SegFormer-B0. |
| Etapa_03_Classificacao_Guiada.ipynb | Classificação utilizando regiões de interesse obtidas pela segmentação. |
| Etapa_04_Consolidacao.ipynb | Consolidação e comparação dos resultados experimentais. |
| splits.csv | Divisão dos dados experimentais. |
| Arquivos CSV | Métricas, resultados consolidados e análises estatísticas. |
| Arquivos PNG | Gráficos, matrizes de confusão e exemplos visuais. |

## 4. Ambiente computacional

Os experimentos foram desenvolvidos no Google Colab, com aceleração por GPU via CUDA.

Principais bibliotecas:

- PyTorch 2.14.1+cu130;
- torchvision 0.29.1+cu130;
- timm 1.0.31;
- transformers 5.24.0;
- NumPy;
- Pandas;
- Matplotlib;
- Scikit-learn;
- SciPy;
- Pillow.

## 5. Instruções de execução

1. Baixar o conjunto de dados BRISC.
2. Organizar os arquivos no Google Drive.
3. Abrir os notebooks no Google Colab.
4. Ajustar os caminhos dos arquivos conforme a organização do Google Drive.
5. Utilizar a divisão corrigida disponível no arquivo splits.csv.
6. Habilitar a GPU para os treinamentos.
7. Executar os notebooks na ordem das Etapas 1, 2, 3 e 4.

A Etapa 4 depende dos arquivos gerados pelas etapas anteriores, incluindo as planilhas de métricas, previsões e, para determinadas avaliações, os pesos dos modelos treinados.

## 6. Principais resultados

Os experimentos foram realizados considerando as sementes 0, 1 e 2.

| Métrica | Resultado médio |
|---|---:|
| F1-macro — Classificação com imagens completas | 98,94% |
| F1-macro — Classificação guiada pela segmentação | 97,63% |
| Dice global — Segmentação | 0,8526 |
| IoU global — Segmentação | 0,7697 |

A classificação guiada pela segmentação apresentou redução de 1,31 ponto percentual no F1-macro.

O teste de McNemar identificou diferenças estatisticamente significativas nas sementes 0 e 2, favorecendo a classificação com imagens completas.

## 7. Conclusão

Os resultados não sustentaram a hipótese de que a utilização de regiões de interesse obtidas pela segmentação melhora o desempenho da classificação no protocolo experimental adotado.

A qualidade da segmentação, isoladamente, não garante uma classificação correta, indicando a possível relevância das informações contextuais presentes nas imagens completas.

## 8. Reprodutibilidade

São disponibilizados os notebooks, a divisão dos dados, as planilhas de resultados e as figuras produzidas durante o projeto.

Os notebooks publicados não contêm as saídas das células. Os resultados experimentais estão disponibilizados separadamente nas planilhas e figuras.

O conjunto de dados deve ser obtido na fonte original, e os pesos dos modelos devem ser gerados durante a execução dos treinamentos.
