# Registro de experimentos e decisões

## Dados e decisões

- **Fonte:** vídeo público de Diego Rhamon ([YouTube](https://www.youtube.com/watch?v=86pHcrmJo7w)), Revap, 19/07/2021. Uso de vídeo da internet autorizado pela professora.
- **Horários e aceleração:** horários marcados no vídeo; horários dos quadros calculados com o fator de aceleração (≈ 16,7× em `ev01`, ≈ 7,5× em `ev02`).
- **Anotação:** anotação manual no MakeSense, classe única `pluma`. Anotações em `annotationsev01/` e `annotationsev02/`.
- **Divisão por tomada/evento:**
  - Treino: `ev01-a`, `ev01-b`, `ev01-d` (50 quadros)
  - Validação: `ev01-c` (16 quadros)
  - Teste: `ev02-a` (36 quadros)
  - **Total:** 102 quadros, todos com pluma.
- **Pluma mínima:** máscaras com área < 3% da imagem têm centroide e orientação descartados (limiar escolhido pela autora).
- **Vento:** ERA5 via Open-Meteo, 10 m, em m/s (`wind_speed_unit='ms'`), associado ao horário mais próximo (`merge_asof`, tolerância de 2 h).

## `pluma_ev01_v1` (treino do YOLO)

- **Modelo e ambiente:** `yolo11n.pt` (pesos pré-treinados) | Ultralytics `8.4.228` | Torch `2.14.1+cu130` | Python `3.13.16` | GPU Tesla T4
- **Parâmetros:** `imgsz=640`, épocas = `100` (paciência `30`), `batch=8`, `seed=42`, `deterministic=True`, aumento de dados padrão do Ultralytics
- **Métricas Ultralytics (`IoU 0,5`):**

| Conjunto | Precisão | Recall | mAP50 | mAP50-95 |
| :--- | :---: | :---: | :---: | :---: |
| **Validação (`ev01-c`)** | 0,996 | 1,00 | 1,00 | 0,64 |
| **Teste (`ev02-a`)** | 0,591 | 0,611 | 0,447 | 0,138 |

- **Análise de sensibilidade (`IOU_ACERTO = 0,3`):** teste 23/36 quadros detectados (IoU médio `0,57`); validação 16/16 (IoU médio `0,82`).
- **Pesos:** `modelagem_pluma/runs/pluma_ev01_v1/weights/best.pt` (Google Drive)
- **Limitações:** poucas imagens; validação e treino do mesmo evento; teste do mesmo dia e local; um único autor de vídeo; teste de falsos positivos limitado a uma só cena (ver abaixo).

## Teste de falsos positivos (negativoYOLO.ipynb)

- **Dados:** 10 quadros sem pluma (`neg_final_00.jpg` a `neg_final_09.jpg`), extraídos com espaçamento uniforme de `revap_final_sem_fumaca.mp4` (7,1 s, 30 fps), trecho final do vídeo original (03:31 a 03:40), cortado do clipe principal
- **Modelo:** `best.pt` da rodada `pluma_ev01_v1`, `imgsz=640`
- **Resultado:** 0/10 falsos positivos com `conf >= 0,25` e com `conf >= 0,50`
- **Arquivos:** `results/negativos_yolo.csv` e `results/negativos_yolo.png`
- **Limitação:** quadros de uma única cena de ~7 s, quase idênticos entre si; o resultado indica baixo falso alarme nesse fundo, sem representar nuvens, névoa ou outras fontes emissoras

## SAM

- **Checkpoint:** `vit_b` (`sam_vit_b_01ec64.pth`), `SEED = 42`
- **Caixa manual (notebooks 04):** atributos em `results/atributos_sam_ev01_treino.csv` e `results/atributos_sam_ev02_teste.csv`
- **Caixa do YOLO (notebook 05):** atributos em `results/atributos_sam_yolo_ev02-a.csv`; comparação em `results/comparacao_sam_yolo_ev02-a.csv`
- **Controle de qualidade:** suspeita se `score < 0,85`, caixa preenchida `> 0,80`, `>= 3` bordas tocadas ou `> 15%` fora da caixa; nesses casos usa-se a candidata mais escura que o resto da caixa (`multimask_contraste`)
  - `ev01`: 49 dos 66 quadros sinalizados como suspeitos; 44 com `multimask_contraste` e 22 com a máscara direta
- **Super-resolução:** não realizada
