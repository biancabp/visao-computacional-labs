# Visão computacional: classificação, detecção e landmarks

Três laboratórios de visão computacional com PyTorch, feitos na disciplina de **Aprendizado Profundo (IMD/UFRN)**. Os notebooks partem do material da disciplina; as seções marcadas como *Exercício* (escolha do problema, montagem do dataset, decisões de modelagem, treino e análise dos resultados) foram feitas por mim.

| Lab | Problema | Abordagem | Resultado |
|---|---|---|---|
| [01-classificador-de-imagens](01-classificador-de-imagens) | Classificar três aves brasileiras: bem-te-vi, joão-de-barro e sabiá-laranjeira | Dataset próprio montado a partir de busca de imagens, *data augmentation* escolhido para preservar a cor (que separa as espécies) e *transfer learning* com EfficientNet-B0 | 83% de acurácia no teste (12 imagens) |
| [02-ajuste-fino-yolo](02-ajuste-fino-yolo) | Detectar canecas e canetas | Rotulação assistida com YOLO-World, revisão das anotações e ajuste fino do YOLO | mAP50 de 0,73 na validação; análise de erros com imagens novas |
| [03-landmarks-mediapipe](03-landmarks-mediapipe) | Reconhecer números de 1 a 5 mostrados com os dedos | 21 pontos da mão (MediaPipe), normalização pela palma com rotação e classificador MLP | 100% no teste, com a ressalva de que as fotos de teste são parecidas com as de treino (discutido no notebook) |

Os datasets de imagens não estão no repositório: os notebooks baixam ou geram as imagens durante a execução. Os números acima são de datasets pequenos e servem para comparar decisões, não como estimativa de desempenho em produção; cada notebook discute essas limitações.

## Tecnologias

Python · PyTorch · torchvision · Ultralytics YOLO · MediaPipe · scikit-learn · Matplotlib

## Como executar

Os notebooks foram feitos para o Google Colab com GPU. Abra o notebook e execute as células em ordem.
