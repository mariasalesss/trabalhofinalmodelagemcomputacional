# Detecção e análise de pluma em vídeo (YOLO + SAM + ERA5)

**Disciplina:** Modelagem Computacional – Profa. Raquel Lobosco – UNIFESP  
**Autora:** Maria Fernanda de Sales Reis  
**Caso de estudo:** pluma/tocha da Refinaria Henrique Lage (Revap), São José dos Campos – SP  
**Vídeo de apresentação:** [assistir no YouTube](https://youtu.be/3cHc2y4vUM4)  

## 1. Objetivo

Construir um fluxo computacional reprodutível que detecta, segmenta e acompanha uma pluma em vídeo, extrai atributos visuais ao longo do tempo e compara o deslocamento aparente com o vento do Copernicus ERA5, deixando explícitas as incertezas (resolução da imagem, geolocalização e escala da grade meteorológica).

## 2. Perguntas de pesquisa

1. A segmentação (SAM) representa de maneira consistente a forma visível da pluma?
2. Como a área aparente, a orientação e o centroide variam entre quadros consecutivos?
3. A direção de deslocamento observada na imagem é compatível com o vento do ERA5 associado ao local e ao horário?
4. *[opcional]* O detector identifica a pluma em diferentes condições de iluminação, distância, contraste e fundo?
5. *[opcional]* A super-resolução melhora a detecção ou a segmentação sem introduzir erros relevantes?

Escopo efetivamente atendido. As perguntas 1 e 2 são respondidas na seção 11. A pergunta 3 é respondida apenas no nível de contexto de intensidade e direção do vento ERA5 por janela de tempo, pois a direção da câmera não está cadastrada e a direção de Δc na imagem não pôde ser convertida para graus geográficos (seções 11.3 e 12). A pergunta 4 é respondida de forma limitada, pois os dados cobrem um único dia e uma única condição de céu (nublado). A pergunta 5 não foi realizada (seção 6.1).

## 3. O que consideramos "pluma"

- **Pluma:** fumaça ou vapor emitido por uma fonte pontual (chaminé, tocha), contínuo e conectado à fonte (foco na emissão visível da pluma, evitando incluir apenas a chama isolada).
- **Não é pluma (exemplos negativos):** nuvens, neblina, chaminés sem emissão, copas de árvores escuras, vapor de origem não industrial.

Os exemplos negativos acima definem o critério de anotação. No conjunto principal de 102 quadros anotados (50 de treino, 16 de validação e 36 de teste), todos contêm pluma. De forma complementar, foi realizado um teste específico de falsos positivos em **10 quadros sem pluma** (`neg_final_00.jpg` a `neg_final_09.jpg`) extraídos do clipe `revap_final_sem_fumaca.mp4` (7,1 s, 30,0 fps), no qual o detector registrou **0/10 falsos positivos (0,0%)** tanto para `conf >= 0,25` quanto para `conf >= 0,50` (seções 11.1 e 12).

## 4. Dados

| ID do clipe | Data | Horário (local / UTC) | Local (lat, lon) | Direção da câmera (°) | Câmera / Fonte | Resolução / fps | Fator de aceleração | Condição do céu | Pluma? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ev01` | 2021-07-19 | 15:08–15:45 BRT / 18:08–18:45 UTC | `-23.19, -45.82` | Não informada (`NaN`) | Panasonic HDC-SD5 + Nikon D800 / Vídeo editado (YouTube – Diego Rhamon) | 1322×734 / 30 fps | ≈ 16,7× | Nublado / céu cinza | sim |
| `ev02` | 2021-07-19 | 16:31–16:40 BRT / 19:31–19:40 UTC | `-23.19, -45.82` | Não informada (`NaN`) | Panasonic HDC-SD5 + Nikon D800 / Vídeo editado (YouTube – Diego Rhamon) | 1322×734 / 30 fps | ≈ 7,5× | Nublado / céu cinza | sim |

- **Origem do vídeo:** foi usado um vídeo público de terceiros, já editado (time-lapse com marca d'água): [https://www.youtube.com/watch?v=86pHcrmJo7w](https://www.youtube.com/watch?v=86pHcrmJo7w). A utilização de vídeo da internet foi autorizada pela professora. Conforme a descrição do vídeo, a filmagem foi feita com **Panasonic HDC-SD5 + Nikon D800**, mostrando dois eventos de emissão de fumaça preta por um *flare* da Refinaria Henrique Lage (Revap), em São José dos Campos (SP), ocorridos entre 15:08 e 15:45 e entre 16:31 e 16:40 de 19 de julho de 2021.
- **Horários:** os horários (local) estão marcados no próprio vídeo. O horário de cada quadro em `frames_metadata.csv` foi calculado a partir dessas marcações e do fator de aceleração do clipe, que é a razão entre o intervalo de tempo real indicado no vídeo e o tempo de vídeo decorrido (≈ 16,7× em `ev01`: 2203 s reais em 132 s de vídeo; ≈ 7,5× em `ev02`: 525 s reais em 70 s de vídeo). O fator, portanto, é uma estimativa a partir das marcações do vídeo, e não um dado de metadados da câmera. Os horários dos quadros intermediários herdam a incerteza dessa estimativa.

### Registros e preservação dos dados

- Vídeo original (`revap_2021-07-19.mp4`) e quadros/máscaras pesados ficam no Google Drive (`modelagem_pluma/`) e fora do Git via `.gitignore`.
- Cada transformação (extração de quadros, redimensionamento, etc.) é registrada e os originais são preservados.
- Horários armazenados em UTC, mantendo o horário local de Brasília (UTC−3).

### Incerteza da localização

- A descrição do vídeo informa apenas que a emissão ocorreu por um *flare* da Refinaria Henrique Lage (Revap), em São José dos Campos (SP), sem coordenadas geográficas exatas da câmera nem da posição exata do *flare* dentro da planta industrial. Assim, as coordenadas `(-23,19; -45,82)` correspondem à área observada (Revap), e não à posição da câmera, e a **incerteza da localização não foi quantificada**.
- Separadamente, a resolução do ERA5 (grade de `0,25°`, ~25 km) limita a representatividade do vento em relação ao ponto observado (seção 10).
- Não há calibração métrica da câmera.

## 5. Divisão dos dados

A divisão é feita por clipe/sequência (e, quando possível, por local e data), nunca por quadro: quadros consecutivos são quase idênticos e a divisão aleatória superestimaria o desempenho.

| Conjunto | Clipes / Sequências | Nº de quadros | Observação |
| :--- | :--- | :---: | :--- |
| **Treino** | `ev01-a`, `ev01-b`, `ev01-d` | 50 | Anotação manual no MakeSense |
| **Validação** | `ev01-c` | 16 | Mesmo dia/local do treino; não substitui teste independente |
| **Teste** | `ev02-a` | 36 | Mesmo dia e local do treino, em janela horária posterior |
| **Total** | — | 102 | Todos os quadros contêm pluma |

A validação (`ev01-c`) pertence ao mesmo evento do treino, e o teste (`ev02`) é de outro horário, porém do mesmo dia e local. Portanto, nenhum conjunto é independente em local/data, e o desempenho no teste deve ser lido como generalização para outro horário, e não para outro cenário.

## 6. Pipeline

`vídeo` → `extração de quadros` → `anotação (caixa da pluma)` → `YOLO (detecção)` → `SAM (máscara a partir da caixa)` → `controle de qualidade e revisão da máscara` → `atributos por quadro (área, largura, altura, razão, centroide, orientação, % da imagem)` → `associação entre quadros (centroide/IoU)` → `deslocamento aparente Δc` → `comparação com vento ERA5 (u10, v10)`

### 6.1 Super-resolução

Não realizada neste trabalho (item opcional do guia, seção 5). A pergunta de pesquisa 5 permanece em aberto. Como trabalho futuro, recomenda-se comparar detecção e segmentação com e sem super-resolução nas mesmas imagens, mantendo vinculadas a imagem original e a ampliada.

## 7. Estrutura do repositório

```text
.
├── README.md
├── .gitignore
├── frames_metadata.csv              # tabela de metadados dos 102 quadros
├── annotationsev01/                 # anotações no formato YOLO (.txt) do 1º evento
├── annotationsev02/                 # anotações no formato YOLO (.txt) do 2º evento
├── docs/
│   └── registro_experimentos.md     # registro de decisões, versões e experimentos
├── notebooks/
│   ├── 02_preparo_dados.ipynb
│   ├── 03_treino_yolo.ipynb
│   ├── 04_sam_atributos.ipynb
│   ├── 04_sam_atributosev01.ipynb
│   ├── 05_sam_com_yolo.ipynb
│   ├── 06_ventoERA5.ipynb
│   └── negativoYOLO.ipynb           # teste de falsos positivos em quadros sem pluma
└── results/
    ├── atributos_sam_ev01_treino.csv
    ├── atributos_sam_ev02_teste.csv
    ├── atributos_sam_yolo_ev02-a.csv
    ├── comparacao_sam_yolo_ev02-a.csv
    ├── sam_era5_cruzado.csv
    ├── negativos_yolo.csv           # resultado do teste de falsos positivos (10 quadros sem pluma)
    ├── negativos_yolo.png           # figura com as previsões nos quadros sem pluma
    ├── results_sam/                 # figuras das séries, exemplos de máscaras e cruzamento ERA5
    └── results_sam_yolo/            # figuras de contornos e séries comparando caixa manual × YOLO
```

## 8. Como reproduzir

1. Abrir os notebooks no Google Colab com GPU (Tesla T4) e montar o Google Drive (`/content/drive/MyDrive/modelagem_pluma`).
2. Instalar as dependências (`ultralytics`, `segment-anything`, `opencv-python`, `xarray`, `netCDF4`, `pandas`, `numpy`, `matplotlib`, `requests`). Ambiente do treino do YOLO: Python `3.13.16`, `ultralytics` `8.4.228`, `torch` `2.14.1+cu130`.
3. Rodar os notebooks na sequência: `02_preparo_dados.ipynb` → `03_treino_yolo.ipynb` → `04_sam_atributosev01.ipynb` / `04_sam_atributos.ipynb` → `05_sam_com_yolo.ipynb` → `06_ventoERA5.ipynb` → `negativoYOLO.ipynb` (teste de falsos positivos).
4. A semente é fixa em `SEED = 42` nos notebooks de treino e segmentação (YOLO, NumPy e PyTorch).

Pesos e arquivos pesados ficam no Google Drive: pesos do YOLO em `modelagem_pluma/runs/pluma_ev01_v1/weights/best.pt`; checkpoint do SAM baixado de [https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth](https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth).

## 9. Modelos e configuração

### 9.1 Detector YOLO

| Parâmetro | Valor |
| :--- | :--- |
| **Modelo / versão** | Ultralytics YOLO11n (`yolo11n.pt`, pesos pré-treinados COCO) |
| **Versão do pacote** | `ultralytics` `8.4.228` (Python `3.13.16`, `torch` `2.14.1+cu130`, GPU Tesla T4) |
| **Resolução de entrada** | 640 |
| **Épocas** | 100 (treino completo; paciência de 30 épocas para parada antecipada) |
| **Tamanho do lote** | 8 |
| **Semente** | 42 (`deterministic=True`) |
| **Aumento de dados** | Padrão do Ultralytics (nenhum parâmetro de aumento foi alterado) |
| **Divisão** | Por clipe/sequência (sem vazamento de quadros vizinhos entre treino e validação) |
| **Classe(s)** | `pluma` |
| **Limiar de confiança** | 0,25 (previsões por quadro); acerto por `IoU >= 0,5` (referência) |

### 9.2 Segmentação SAM

| Parâmetro | Valor |
| :--- | :--- |
| **Modelo / checkpoint** | Segment Anything `vit_b` (`sam_vit_b_01ec64.pth`) |
| **Prompt** | Caixa. Manual (notebooks 04) e prevista pelo YOLO (notebook 05) |
| **Controle de qualidade** | Máscara marcada como suspeita (`revisar = True`) se `score < 0,85`, ou caixa preenchida `> 0,80`, ou máscara tocando `>= 3` bordas da caixa, ou `> 15%` da máscara fora da caixa. Em casos suspeitos, o SAM gera 3 candidatas e fica a mais escura que o resto da caixa e que respeita a caixa (`multimask_contraste`) |
| **Quadros com pluma mínima** | Máscara com área `< 3%` da imagem: centroide e orientação descartados (`pluma_pequena`); limiar escolhido pela autora |
| **Resultado do controle (`ev01`)** | Dos 66 quadros de `ev01`, 49 foram marcados como suspeitos e 17 não; 44 usaram a máscara `multimask_contraste` e 22 a máscara direta da caixa |
| **Revisão visual das máscaras** | Inspecionados visualmente todos os **66 quadros** de `ev01` (`results/results_sam/revisao_ev01_treino_todos.png` com 66 quadros e `results/results_sam/revisao_ev01_treino_marcados.png` com 49 marcados): **52 de 66 (~79%)** apresentaram problemas relevantes (preenchimento quase retangular da caixa incluindo céu cinzento e marca d'água nas sequências `ev01-b`, `ev01-c` e `ev01-d`, além de fragmentação em bordas difusas) e **14 de 66 (~21%)** delimitaram satisfatoriamente o corpo visível da pluma |

A máscara automática é tratada como uma proposta, e não como referência perfeita. Não há máscaras de referência desenhadas à mão; por isso, as comparações da seção 11.2 medem a concordância entre dois prompts (caixa manual × caixa YOLO), e não a acurácia contra uma máscara validada.

## 10. Dados meteorológicos (ERA5)

- **Produto:** ERA5 (Copernicus C3S), série horária no ponto da Revap, obtida pela API de arquivo do Open-Meteo (`[archive-api.open-meteo.com/v1/era5](https://archive-api.open-meteo.com/v1/era5)`), que serve os dados do ERA5.
- **Variáveis:** velocidade e direção do vento a 10 m (`wind_speed_10m`, `wind_direction_10m`), com a velocidade solicitada em m/s (`wind_speed_unit='ms'`; o padrão da API é km/h). As componentes `u10` e `v10` são derivadas no notebook.
- **Nível:** 10 m acima da superfície.
- **Resolução:** espacial `0,25°`; temporal horária. A direção é entregue em graus inteiros.
- **Período:** 19/07/2021 (o notebook baixa o intervalo dos quadros mais 1 dia de margem), cobrindo os horários dos eventos (18:08–18:45 UTC no `ev01` e 19:31–19:40 UTC no `ev02`).
- **Ponto / área:** Revap, São José dos Campos – SP (`lat = -23.19`, `lon = -45.82`).
- **Associação imagem–vento:** conversão do horário de Brasília (UTC−3) para UTC e associação ao registro horário mais próximo (`pandas.merge_asof`, `direction='nearest'`, tolerância de 2 h), no notebook `06_ventoERA5.ipynb`. Não é feita interpolação temporal nem espacial. Como o vento é horário, todos os quadros de um mesmo clipe recebem praticamente o mesmo valor (`ev01`: registros de 18:00 e 19:00 UTC; `ev02`: registro de 20:00 UTC, o mais próximo de 19:31–19:40 UTC).
- **Convenção:** `u` positivo para leste e `v` positivo para norte. A direção de onde o vento vem é `atan2(-u, -v)` em graus, módulo 360; a direção para onde ele vai é a oposta (soma ou subtrai 180°).

### Vento do ERA5 na posição da Revap durante os eventos do vídeo

Valores de `results/sam_era5_cruzado.csv`:

| Evento | Horário (Brasília) | Horário (UTC) | Velocidade (m/s) | Vento vem de | Pluma vai para |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **1º (`ev01`)** | 15:08–15:45 | 18:08–18:45 | 3,9 – 4,4 | 250° – 252° (oés-sudoeste) | 70° – 72° (lés-nordeste) |
| **2º (`ev02`)** | 16:31–16:40 | 19:31–19:40 | 2,2 | 240° (oés-sudoeste) | 60° (lés-nordeste) |

*Direções em graus a partir do norte, no sentido horário (0° = norte, 90° = leste).*

## 11. Resultados

### 11.1 Detector YOLO (`03_treino_yolo.ipynb`)

- Na validação no mesmo evento (`ev01-c`, 16 quadros), o modelo atingiu precisão de 0,996, recall de 1,00, mAP50 de 1,00 e mAP50-95 de 0,64 (indicativo apenas, por compartilhar o mesmo evento e cena do treino).
- No conjunto de teste (`ev02-a`, 36 quadros), com limiar padrão (`IoU >= 0,5`), obteve precisão de 0,59, recall de 0,61, mAP50 de 0,45 e mAP50-95 de 0,14.
- Na análise de sensibilidade ao IoU (`IOU_ACERTO = 0.3`), o desempenho no teste subiu para 23/36 quadros detectados (63,9%, com IoU médio = 0,57 nos detectados), enquanto na validação ficou em 16/16 (IoU médio = 0,82). O limiar de 0,3 foi usado apenas como análise de sensibilidade da métrica de acerto; o resultado com 0,5 permanece como referência.
- **Exemplos negativos (teste complementar):** em **10 quadros sem pluma** (`neg_final_00.jpg` a `neg_final_09.jpg`) extraídos de `revap_final_sem_fumaca.mp4` (7,1 s, 30,0 fps), avaliados com `best.pt` (`imgsz = 640`), o detector registrou **0/10 falsos positivos (0,0%)** tanto com limiar `conf >= 0,25` quanto com `conf >= 0,50`. Como se trata de uma amostra reduzida e de um cenário específico, o resultado é um indício pontual de baixa taxa de falso alarme nesse fundo, sem substituir testes em cenas variadas de nuvens, névoa ou outras fontes emissoras.
- A conferência das caixas anotadas mostrou que as caixas manuais têm área média semelhante entre `ev02-a` (0,418) e `ev01-a` (0,423), cobrindo cerca de 42% da imagem ao incluir a névoa ao redor; já as caixas previstas pelo YOLO são mais justas sobre o corpo denso da fumaça, e os quadros finais (`f033`–`f035`) apresentam pluma muito difusa contra o céu cinza.

### 11.2 Segmentação com SAM: caixa manual × caixa YOLO (`05_sam_com_yolo.ipynb`)

- Nos 36 quadros do `ev02-a`, 23 quadros (63,9%) possuem máscara gerada pelos dois métodos e 13 quadros (36,1%) ficam registrados como lacuna (sem detecção pelo YOLO), sem interpolar trajetórias inexistentes.
- Entre os 23 quadros com máscara de ambos os métodos, o IoU das máscaras teve mediana de 0,49, média de 0,49 e mínimo de 0,03, com 6/23 quadros (26,1%) atingindo `IoU >= 0,7`.
- A diferença mediana de área ficou em -12,3 pontos percentuais da imagem (máscara via caixa do YOLO mais contida que a via caixa manual), refletida nas séries de área e centroide e nas figuras de contornos (verde = manual, vermelho = YOLO).
- Esses valores medem a concordância entre dois prompts; não são acurácia contra máscara de referência (seção 9.2).

### 11.3 Dinâmica aparente e cruzamento com o ERA5 (`04_sam_*` e `06_ventoERA5.ipynb`)

- A pluma cresce em pulsos: a área varia de cerca de 9% a 50% da imagem, com trechos em que a fumaça se rarefaz fortemente e sobra apenas a emissão junto à tocha.
- O deslocamento do centroide (Δc) é uma medida aparente no plano da imagem, misturando translação e expansão/retração da máscara. A taxa `deslocamento_aparente_px_por_min` é calculada em pixels por minuto de tempo real, usando os horários dos quadros (que já incorporam o fator de aceleração, seção 4); não há calibração métrica.
- No cruzamento temporal com o ERA5 (`results/sam_era5_cruzado.csv` e a figura `cruzamento_sam_era5.png` em `results/results_sam/`), observa-se redução da intensidade do vento entre a janela do `ev01` (3,9–4,4 m/s) e a do `ev02` (2,2 m/s), com direção de origem estável (240°–252°), servindo como contexto meteorológico de escala regional para interpretar os dois blocos de observação.
- **Direção × vento (pergunta 3):** a comparação em graus entre a direção de Δc na imagem e a direção do vento não foi realizada: ela exige a direção (azimute) da câmera, que é desconhecida (`NaN`), por se tratar de vídeo de terceiros. O cruzamento atual compara apenas a evolução temporal de intensidade e a direção do vento por janela.

## 12. Limitações e incertezas

- Os atributos descrevem a projeção da pluma na imagem; sem calibração da câmera não são dimensões físicas.
- O deslocamento aparente (pixels/min) não é velocidade real nem vento; o vento do ERA5 não é uma trajetória prevista por modelo físico.
- A grade do ERA5 (~25 km) representa condições de escala mais ampla e pode não capturar turbulência ou microambiente local da tocha. O vento horário é praticamente constante dentro de cada clipe.
- O vento é o de 10 m acima da superfície, que pode diferir do vento na altura em que a pluma se desenvolve.
- A direção da câmera (`direcao_camera_deg`) não está cadastrada (`NaN`), o vídeo (captado com Panasonic HDC-SD5 + Nikon D800) é editado, acelerado e com marca d'água, e a perspectiva afeta o movimento aparente. Por isso, a compatibilidade direcional entre imagem e vento não foi testada.
- A localização informada é a da área observada (Revap), e não a da câmera (não especificada na descrição do vídeo), e sua incerteza não foi quantificada.
- Os horários vêm das marcações do vídeo e do fator de aceleração estimado (≈ 16,7× e ≈ 7,5×); erros nessa estimativa se propagam para os horários dos quadros e para o cálculo de px/min.
- Compatibilidade temporal ou direcional indica associação possível, não causalidade.
- A máscara automática do SAM é uma proposta sujeita a erros em bordas difusas, baixo contraste ou marca d'água; não há máscaras de referência desenhadas manualmente para medir sua acurácia. Dos 66 quadros de `ev01`, 49 foram sinalizados pelo controle automático como suspeitos e, na revisão visual manual, 52 de 66 (~79%) apresentaram falhas relevantes (preenchimento retangular da caixa incluindo céu e marca d'água ou fragmentação nas bordas difusas).
- Quadros sem detecção do YOLO permanecem como lacunas, sem interpolação forçada de trajetória.
- Os 102 quadros do conjunto principal contêm pluma; o teste complementar com 10 quadros sem pluma (`revap_final_sem_fumaca.mp4`) resultou em 0/10 falsos positivos (`conf >= 0,25` e `conf >= 0,50`), mas trata-se de amostra pequena e de um cenário específico, sem avaliação ampla em nuvens, névoa ou outras fontes.
- Conjunto restrito a um único dia (2021-07-19), um local (Revap), um único autor de vídeo e condição de céu nublado, com dois eventos (`ev01` e `ev02`). Treino, validação e teste compartilham dia e local.
- A super-resolução não foi avaliada.

## 13. Reprodutibilidade e registro de decisões

- As decisões, versões de dados e experimentos estão em [docs/registro_experimentos.md](docs/registro_experimentos.md).
- **Dados:** `frames_metadata.csv` (102 quadros), anotações em `annotationsev01/` e `annotationsev02/`, divisão descrita na seção 5.
- **Modelos:** configuração do YOLO (seção 9.1) e do SAM (seção 9.2), semente fixa (`SEED = 42`).
- **Resultados:** tabelas em `results/` e figuras em `results/results_sam/` e `results/results_sam_yolo/`.
- **Pesos e previsões:** ficam no Google Drive (seção 8), com o nome da rodada `pluma_ev01_v1` como identificador de versão.

## 14. Referências

- Hersbach, H. et al. (2023). *ERA5 hourly data on single levels from 1940 to present*. Copernicus Climate Change Service (C3S) CDS. `doi:10.24381/cds.adbb2d47`
- Kirillov, A. et al. (2023). *Segment Anything*. ICCV 2023.
- Ultralytics YOLO: [https://docs.ultralytics.com](https://docs.ultralytics.com)
- Guia do projeto: Profa. Raquel Lobosco, *Projeto de detecção e análise de pluma*, Modelagem Computacional, UNIFESP.