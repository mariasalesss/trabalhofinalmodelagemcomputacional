# Detecção e análise de pluma em vídeo (YOLO + SAM + ERA5)

**Disciplina:** Modelagem Computacional – Profa Raquel Lobosco – UNIFESP
**Autora:** Maria Fernanda de Sales Reis
**Caso de estudo:** pluma/tocha da Refinaria Henrique Lage (Revap), São José dos Campos – SP

## 1. Objetivo

Construir um fluxo computacional reprodutível que **detecta, segmenta e acompanha uma pluma** em vídeo, extrai atributos visuais ao longo do tempo e **compara o deslocamento aparente** com o vento do Copernicus ERA5, deixando explícitas as incertezas (resolução da imagem, geolocalização e escala da grade meteorológica).

## 2. Perguntas de pesquisa

1. A segmentação (SAM) representa de maneira consistente a forma visível da pluma?
2. Como a área aparente, a orientação e o centroide variam entre quadros consecutivos?
3. A direção de deslocamento observada na imagem é compatível com o vento do ERA5 associado ao local e ao horário?
4. [opcional] O detector identifica a pluma em diferentes condições de iluminação, distância, contraste e fundo?
5. [opcional] A super-resolução melhora a detecção ou a segmentação sem introduzir erros relevantes?

## 3. O que consideramos "pluma"

- **Pluma:** fumaça ou vapor emitido por uma fonte pontual (chaminé, tocha), contínuo e conectado à fonte (foco na emissão visível da pluma, evitando incluir apenas a chama isolada).
- **Não é pluma (exemplos negativos):** nuvens, neblina, chaminés sem emissão, copas de árvores escuras, vapor de origem não industrial.

## 4. Dados

| ID do clipe | Data | Horário (local / UTC) | Local (lat, lon) | Direção da câmera (°) | Câmera / Fonte | Resolução / fps | Condição do céu | Pluma? |
|---|---|---|---|---|---|---|---|---|
| ev01 | 2021-07-19 | 15:08–15:45 BRT / 18:08–18:45 UTC | -23.19, -45.82 | Não informada (`NaN`) | Vídeo editado (YouTube – Diego Rhamon) | 1322×734 / 30 fps | Nublado / céu cinza | sim |
| ev02 | 2021-07-19 | 16:31–16:40 BRT / 19:31–19:40 UTC | -23.19, -45.82 | Não informada (`NaN`) | Vídeo editado (YouTube – Diego Rhamon) | 1322×734 / 30 fps | Nublado / céu cinza | sim |

- Vídeo original (`revap_2021-07-19.mp4`) e quadros/máscaras pesados ficam no Google Drive (`modelagem_pluma/`) e fora do Git via `.gitignore`.
- Cada transformação (extração de quadros, redimensionamento, etc.) é registrada e os originais são preservados.
- Horários armazenados em **UTC**, mantendo o horário local de Brasília (UTC−3).
- Incerteza da localização: grade ERA5 de 0,25° (~25 km) em torno de (-23,19; -45,82); sem calibração métrica da câmera.

## 5. Divisão dos dados

A divisão é feita **por clipe/sequência (e, quando possível, por local e data)**, nunca por quadro: quadros consecutivos são quase idênticos e a divisão aleatória superestimaria o desempenho.

| Conjunto | Clipes / Sequências | Nº de quadros | Observação |
|---|---|---|---|
| Treino | `ev01` (trechos de treino, ex.: `ev01-a`, `ev01-b`, `ev01-d`) | 57 (ou conforme divisão por clipe no notebook 03) | Anotação manual no MakeSense |
| Validação | `ev01` (trecho reservado, ex.: `ev01-c` ou `ev01-d`) | 9–16 (conforme divisão por clipe) | Mesmo dia/local do treino; não substitui teste independente |
| Teste | `ev02` (`ev02-a`) | 36 | Mesmo dia e local do treino, em janela horária posterior |

## 6. Pipeline

```text
vídeo -> extração de quadros -> anotação (caixa da pluma)
      -> YOLO (detecção) -> SAM (máscara a partir da caixa) -> revisão manual
      -> atributos por quadro (área, largura, altura, razão, centroide, orientação, % da imagem)
      -> associação entre quadros (centroide/IoU) -> deslocamento aparente Δc
      -> comparação com vento ERA5 (u10, v10)
