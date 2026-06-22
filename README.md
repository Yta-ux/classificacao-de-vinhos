# Classificacao de vinhos com MLP

Notebook de classificacao multiclasse usando rede neural densa.

## Ideia

O objetivo e classificar amostras de vinho em uma das 3 classes do dataset `wine` com uma MLP simples, mostrando o fluxo basico de uma rede neural totalmente conectada.

## O que este notebook cobre

1. Imports
2. Carregamento e exploracao do dataset
3. Separacao treino/teste e normalizacao
4. Montagem da MLP
5. Compilacao e treino
6. Leitura da curva de treino
7. Avaliacao no teste

## Dados usados

Dataset `load_wine()` do scikit-learn.

Ele contem 13 atributos quimicos por amostra e 3 classes de vinho.

## Pipeline

```mermaid
flowchart LR
  A[load_wine] --> B[Split treino/teste]
  B --> C[StandardScaler]
  C --> D[MLP densa]
  D --> E[Treino]
  E --> F[Acuracia e curva]
  F --> G[Avaliacao final]
```

## Modelo usado

MLP com camadas densas em Keras/TensorFlow.
Como e um problema multiclasse, a saida usa `softmax` e a funcao de perda e `sparse_categorical_crossentropy`.

## Saidas esperadas

- Acuracia de treino e validacao
- Curva de aprendizado
- Acuracia final no teste
- Leitura geral do comportamento do modelo

## Como usar

Abra `classificacao-de-vinhos-mlp.ipynb` e execute as celulas em ordem.

## Observacao

Este notebook e uma introducao pratica ao uso de redes neurais densas em classificacao multiclasse.
