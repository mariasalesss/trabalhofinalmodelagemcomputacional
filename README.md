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

vídeo -> extração de quadros -> anotação (caixa da pluma)
      -> YOLO (detecção) -> SAM (máscara a partir da caixa) -> revisão manual
      -> atributos por quadro (área, largura, altura, razão, centroide, orientação, % da imagem)
      -> associação entre quadros (centroide/IoU) -> deslocamento aparente Δc
      -> comparação com vento ERA5 (u10, v10)
      
## 7. Estrutura do repositório

    .
    ├── README.md
    ├── .gitignore
    ├── frames_metadata.csv              # tabela de metadados dos 102 quadros
    ├── annotationsev01/                 # anotações no formato YOLO (.txt) do 1º evento
    ├── annotationsev02/                 # anotações no formato YOLO (.txt) do 2º evento
    ├── notebooks/
    │   ├── 02_preparo_dados.ipynb
    │   ├── 03_treino_yolo.ipynb
    │   ├── 04_sam_atributos.ipynb
    │   ├── 04_sam_atributosev01.ipynb
    │   ├── 05_sam_com_yolo.ipynb
    │   └── 06_ventoERA5.ipynb
    └── results/
        ├── atributos_sam_ev01_treino.csv
        ├── atributos_sam_ev02_teste.csv
        ├── atributos_sam_yolo_ev02-a.csv
        ├── comparacao_sam_yolo_ev02-a.csv
        ├── sam_era5_cruzado.csv
        ├── results_sam/                 # figuras das séries, exemplos de máscaras e cruzamento ERA5
        └── results_sam_yolo/            # figuras de contornos e séries comparando caixa manual × YOLO


## 8. Como reproduzir

1. Abrir os notebooks no Google Colab com GPU (Tesla T4) e montar o Google Drive (`/content/drive/MyDrive/modelagem_pluma`).
2. Instalar as dependências necessárias (`ultralytics`, `segment-anything`, `opencv-python`, `xarray`, `netCDF4`, `pandas`, `numpy`, `matplotlib`, `requests`).
3. Rodar os notebooks na sequência (`02_preparo_dados.ipynb` → `03_treino_yolo.ipynb` → `04_sam_atributosev01.ipynb` / `04_sam_atributos.ipynb` → `05_sam_com_yolo.ipynb` → `06_ventoERA5.ipynb`).
4. Manter `SEED` fixa nos experimentos para reprodutibilidade.

## 9. Detector YOLO

| Parâmetro | Valor |
|---|---|
| Modelo / versão | Ultralytics YOLO (`yolo11n.pt`) |
| Resolução de entrada | 640 |
| Épocas | 50 |
| Semente | 0 |
| Divisão | Por clipe/sequência (sem vazamento de quadros vizinhos entre treino e validação) |
| Classe(s) | `pluma` |

## 10. Dados meteorológicos (ERA5)

- **Produto:** ERA5 hourly data on single levels (Copernicus Climate Data Store / série horária associada ao ponto).
- **Variáveis:** componentes `u10` e `v10` do vento a 10 m, em m/s (e velocidade/direção derivadas).
- **Resolução:** espacial 0,25°; temporal horária.
- **Período:** 19/07/2021, cobrindo os horários dos eventos (`18:08–18:45 UTC` no `ev01` e `19:31–19:40 UTC` no `ev02`).
- **Ponto / área:** Refinaria Henrique Lage (Revap), São José dos Campos – SP (`lat = -23.19`, `lon = -45.82`).
- **Associação imagem–vento:** conversão de horário de Brasília (UTC−3) para UTC e associação temporal (`merge_asof` / interpolação) no notebook `06_ventoERA5.ipynb`.
- **Convenção:** `u` positivo para leste e `v` positivo para norte. A direção de **onde o vento vem** é `atan2(-u, -v)` em graus, módulo 360; a direção **para onde ele vai** é a oposta (soma ou subtrai 180°).

### Vento do ERA5 na posição da Revap durante os eventos do vídeo

| Evento | Horário (Brasília) | Horário (UTC) | Velocidade (m/s) | Vento vem de | Pluma vai para |
|---|---|---|---|---|---|
| 1º (`ev01`) | 15:08–15:45 | 18:08–18:45 | 4,1 → 3,9 (grade) / ~4,4–4,9 (série consultada) | ~248° (oés-sudoeste) | ~68° (lés-nordeste) |
| 2º (`ev02`) | 16:31–16:40 | 19:31–19:40 | 3,2 → 3,0 (grade) / ~2,2–2,3 (série consultada) | ~245° (oés-sudoeste) | ~65° (lés-nordeste) |

Direções em graus a partir do norte, no sentido horário (0° = norte, 90° = leste).

## 11. Resultados

### 11.1 Detector YOLO (`03_treino_yolo.ipynb`)
- Na validação no mesmo evento (`ev01-c`, 16 quadros), o modelo atingiu precisão de `0,996`, recall de `1,00`, `mAP50` de `1,00` e `mAP50-95` de `0,64` (indicativo apenas, por compartilhar o mesmo evento e cena do treino).
- No conjunto de teste (`ev02-a`, 36 quadros), com limiar padrão (`IoU >= 0,5`), obteve precisão de `0,59`, recall de `0,61`, `mAP50` de `0,45` e `mAP50-95` de `0,14`.
- Na **análise de sensibilidade ao IoU** (`IOU_ACERTO = 0.3`), o desempenho no teste subiu para `23/36` quadros detectados (`63,9%`, com `IoU médio = 0,57` nos detectados e `0/0` falsos positivos em quadros sem pluma), enquanto na validação ficou em `16/16` (`IoU médio = 0,82`).
- A conferência das caixas anotadas mostrou que as caixas manuais têm área média semelhante entre `ev02-a` (`0,418`) e `ev01-a` (`0,423`), cobrindo cerca de 42% da imagem ao incluir a névoa ao redor; já as caixas previstas pelo YOLO são mais justas sobre o corpo denso da fumaça, e os quadros finais (`f033–f035`) apresentam pluma muito difusa contra o céu cinza.

### 11.2 Segmentação com SAM: caixa manual × caixa YOLO (`05_sam_com_yolo.ipynb`)
- Nos `36` quadros do `ev02-a`, `23` quadros (`63,9%`) possuem máscara gerada pelos dois métodos e `13` quadros (`36,1%`) ficam registrados como lacuna (`sem detecção` pelo YOLO), sem interpolar trajetórias inexistentes.
- Entre os `23` quadros com máscara de ambos os métodos, o `IoU` das máscaras teve mediana de `0,49`, média de `0,49` e mínimo de `0,03`, com `6/23` quadros (`26,1%`) atingindo `IoU >= 0,7`.
- A diferença mediana de área ficou em `-12,3` pontos percentuais da imagem (máscara via caixa do YOLO mais contida que a via caixa manual), refletida nas séries de área e centroide e nas figuras de contornos (`verde = manual`, `vermelho = YOLO`).

### 11.3 Dinâmica aparente e cruzamento com o ERA5 (`04_sam_*` e `06_ventoERA5.ipynb`)
- A pluma cresce em pulsos: a área varia de cerca de 9% a 50% da imagem, com trechos em que a fumaça se rarefaz fortemente e sobra apenas a emissão junto à tocha.
- O deslocamento do centroide (`Δc`) em pixels por minuto é uma medida **aparente** no plano da imagem (sob fator de aceleração do vídeo e sem calibração métrica), misturando translação e expansão/retração da máscara.
- No cruzamento temporal com o ERA5 (`sam_era5_cruzado.csv` e `results/figuras/cruzamento_sam_era5.png`), observa-se redução da intensidade do vento entre a janela do `ev01` e a janela do `ev02`, servindo como contexto meteorológico de escala regional para interpretar os dois blocos de observação.

## 12. Limitações e incertezas

- Os atributos descrevem a **projeção** da pluma na imagem; sem calibração da câmera não são dimensões físicas.
- O deslocamento aparente (pixels/min) **não é** velocidade real nem vento; o vento do ERA5 **não é** uma trajetória prevista por modelo físico.
- A grade do ERA5 (~25 km, nível de 10 m) representa condições de escala mais ampla e pode não capturar turbulência ou microambiente local da tocha.
- A direção da câmera (`direcao_camera_deg`) não está cadastrada (`NaN`), o vídeo é editado e a perspectiva afeta o movimento aparente.
- Compatibilidade temporal ou direcional indica **associação possível**, não causalidade.
- A máscara automática do SAM é uma proposta sujeita a erros em bordas difusas, baixo contraste ou marca d'água do vídeo.
- Quadros sem detecção do YOLO permanecem como lacunas, sem interpolação forçada de trajetória.
- Conjunto restrito a um único dia (`2021-07-19`) e local (Revap), com dois eventos (`ev01` e `ev02`).

## 13. Registro de decisões

As decisões, versões de dados e experimentos estão em [`docs/registro_experimentos.md`](docs/registro_experimentos.md).

## 14. Referências

- Hersbach, H. et al. (2023). *ERA5 hourly data on single levels from 1940 to present*. Copernicus Climate Change Service (C3S) CDS. doi:10.24381/cds.adbb2d47
- Kirillov, A. et al. (2023). *Segment Anything*. ICCV 2023.
- Ultralytics YOLO: https://docs.ultralytics.com
- Guia do projeto: Profa Raquel Lobosco, *Projeto de detecção e análise de pluma*, Modelagem Computacional, UNIFESP.


