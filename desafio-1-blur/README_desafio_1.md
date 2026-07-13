# Desafio 1 — Blur de fundo com preservação da face

Este desafio implementa uma solução simples de visão computacional para simular o efeito de desfoque de fundo usado em chamadas de vídeo.

## Objetivo

Aplicar blur no fundo da imagem mantendo a região da pessoa/face em destaque.

## Pipeline implementado

1. Leitura da imagem com OpenCV.
2. Conversão de BGR para RGB para visualização com Matplotlib.
3. Conversão para escala de cinza.
4. Detecção de face com Haar Cascade.
5. Aplicação de `GaussianBlur` na imagem inteira.
6. Reposição da região original da face sobre a imagem borrada.

## Arquivos esperados

O notebook espera os seguintes arquivos na mesma pasta:

- `VC_Desafio_1_v2.ipynb`
- `desafio_1.jpeg`
- `haarcascade_frontalface_default.xml`
