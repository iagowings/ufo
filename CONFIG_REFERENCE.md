# Referência de Configuração

Todas as constantes ajustáveis do jogo estão no objeto `CONFIG` no topo do arquivo. Este documento explica cada uma e sugere valores para diferentes feelings de gameplay.

## Tela

### `GAME_WIDTH` (atual: 360)

Largura da viewport em pixels. Padrão 360 imita resolução de celulares verticais.

### `GAME_HEIGHT` (atual: 640)

Altura da viewport. Razão de aspecto 9:16 (vertical mobile).

**Mudando:** Se quiser landscape, inverta os valores. Pra desktop, aumente proporcionalmente (ex: 720x1280).

## Chunks

### `CHUNK_SIZE` (atual: 512)

Tamanho em pixels de cada chunk quadrado.

| Valor | Efeito |
|-------|--------|
| 256   | Mais chunks pequenos. Geração mais granular, mas mais overhead. |
| 512   | **Padrão.** Equilíbrio bom entre granularidade e performance. |
| 1024  | Menos chunks grandes. Menos overhead, mas mais memória por chunk. |

Considerar mudar só se notar problemas de performance ou se quiser features menores/maiores.

### `CHUNK_LOAD_RADIUS` (atual: 2)

Quantos chunks ao redor do UFO ficam carregados. Total = (2r+1)².

| Valor | Chunks ativos | Quando usar |
|-------|---------------|-------------|
| 1     | 9             | Dispositivos muito fracos |
| 2     | 25            | **Padrão.** Sem pop-in visível |
| 3     | 49            | Tela maior ou câmera mais ampla |

## UFO

### `UFO_RADIUS` (atual: 25)

Tamanho visual do UFO (raio do círculo principal).

**Não afeta** o raio de abdução — esse é controlado separadamente.

### `UFO_FOLLOW_SPEED` (atual: 0.06)

Fator de interpolação (lerp) entre 0 e 1. Quanto **menor**, mais "preguiçoso" o movimento.

| Valor | Feeling |
|-------|---------|
| 0.02  | Muito flutuante, etéreo. Difícil de controlar. |
| 0.06  | **Padrão.** Sensação de "peso" de UFO. |
| 0.15  | Responsivo, quase travado no dedo. |
| 1.0   | Teleporta (sem suavização). |

### `UFO_ABDUCTION_RANGE` (atual: 55)

Raio em pixels dentro do qual NPCs são abduzidos.

| Valor | Efeito gameplay |
|-------|-----------------|
| 30    | Difícil. Exige precisão. |
| 55    | **Padrão.** Pega NPCs ao "passar por cima". |
| 100   | Fácil. UFO suga tudo perto. |

Considerar tornar isso **escalável com pontuação** — UFO "evolui" e fica mais forte.

## NPCs

### `NPCS_PER_CHUNK` (atual: 8)

Densidade alvo de NPCs por chunk. Real fica entre 60% e 140% disso.

| Valor | Densidade |
|-------|-----------|
| 3     | Esparso. Mundo desolado, "exploração". |
| 8     | **Padrão.** Sempre tem algo pra pegar à vista. |
| 20    | Lotado. Caos visual, ação constante. |

Cuidado com performance se aumentar muito (combinado com 25 chunks ativos = 500 NPCs simultâneos).

### `NPC_FLEE_DISTANCE` (atual: 80)

Distância em pixels em que NPCs detectam o UFO e começam a fugir.

| Valor | Efeito |
|-------|--------|
| 50    | NPCs reagem tarde. Mais fácil pegar. |
| 80    | **Padrão.** Reação "razoável". |
| 150   | NPCs fogem cedo. Cria perseguições mais longas. |

### `NPC_FLEE_SPEED` (atual: 30)

Velocidade de fuga em pixels por segundo.

| Valor | Comparação com UFO |
|-------|-------------------|
| 15    | Bem mais lento que UFO. Fácil pegar. |
| 30    | **Padrão.** UFO sempre alcança. |
| 80    | Quase tão rápido quanto UFO. Exige antecipação. |

## Câmera

### `CAMERA_LERP` (atual: 0.1)

Suavidade da câmera seguindo o UFO. Mesma lógica de UFO_FOLLOW_SPEED.

| Valor | Feeling |
|-------|---------|
| 0.05  | Câmera "atrasa", efeito cinematográfico. |
| 0.1   | **Padrão.** Sente movimento mas não atrapalha. |
| 1.0   | Câmera grudada no UFO. Sem efeito de "espaço". |

## Cores

### `COLORS.*`

Paleta do jogo. Valores em hexadecimal (`0xRRGGBB`).

Mudar a paleta inteira muda a "vibe" do jogo:

**Paleta atual (campo verde diurno):**
- `GRASS_LIGHT`: `0x5a8a4a`
- `GRASS_DARK`: `0x3a6a2a`
- `GRASS_VARIANT`: `0x6a9a5a`
- `ROAD`: `0x555555`
- `ROAD_LINE`: `0xffcc00`
- `WATER`: `0x4488cc`
- `SAND`: `0xd4b896`
- `DIRT`: `0x8b6f47`

**Sugestão noturna:**
- GRASS_LIGHT: `0x2a3a4a`
- GRASS_DARK: `0x1a2a3a`
- GRASS_VARIANT: `0x3a4a5a`
- WATER: `0x224466`

**Sugestão deserto:**
- GRASS_LIGHT: `0xd4b896`
- GRASS_DARK: `0xa48866`
- WATER: `0x88aacc` (oásis raro)

No futuro, biomas terão paletas próprias.

## Como Testar Mudanças

Recomendado mudar uma constante por vez e jogar 30 segundos. Mudanças bem ajustadas em valores de gameplay (FLEE_SPEED, ABDUCTION_RANGE, FOLLOW_SPEED) podem transformar completamente o feeling do jogo.

Salve "presets" interessantes que você descobrir — eles podem virar dificuldades selecionáveis ou poderes coletáveis no jogo final.
