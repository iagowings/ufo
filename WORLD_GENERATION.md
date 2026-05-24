# Geração de Mundo

Este documento explica como o mundo infinito é gerado, gerenciado em memória e mantido determinístico.

## O Problema

Queremos um mundo infinito (UFO "gira a Terra"), mas não podemos gerar tudo de uma vez (memória) nem gerar aleatoriamente toda hora (jogador veria o mundo mudar). Solução: **chunks gerados sob demanda com seed determinística**.

## Sistema de Chunks

### Conceito

O mundo é dividido em quadrados de `CHUNK_SIZE` pixels (padrão: 512x512). Cada quadrado é um "chunk". Chunks são identificados por coordenadas `(cx, cy)` no grid (não pixels).

```
Coordenadas no mundo (pixels)        Coordenadas de chunk (grid)
─────────────────────────────        ───────────────────────────
(0, 0) — origem do mundo             (0, 0) — chunk da origem
(512, 0)                             (1, 0)
(-256, 768)                          (-1, 1)
```

Conversão:
```js
chunkX = Math.floor(worldX / CHUNK_SIZE)
chunkY = Math.floor(worldY / CHUNK_SIZE)
```

### Ciclo de Vida

A cada frame, `ChunkManager.update(ufoX, ufoY)` é chamado:

1. Calcula em qual chunk o UFO está
2. Se mudou de chunk desde o último frame, recalcula o set de chunks ativos
3. Chunks ativos = todos dentro do raio `CHUNK_LOAD_RADIUS` (padrão: 2)
4. Cria chunks faltantes (`new Chunk(scene, cx, cy)`)
5. Destrói chunks fora do raio (`chunk.destroy()`)

Com `CHUNK_LOAD_RADIUS = 2`, existem no máximo `5x5 = 25` chunks na memória a qualquer momento.

### Por Que `CHUNK_LOAD_RADIUS = 2` e Não 1?

Raio 1 (3x3 = 9 chunks) economiza memória, mas o jogador veria chunks aparecendo nas bordas da tela. Raio 2 garante uma "margem" de chunks já carregados além do que está visível, eliminando pop-in. Raio 3 seria seguro mas desperdiça memória.

A fórmula para ajustar: o raio precisa cobrir pelo menos metade da diagonal da tela em chunks.

```
Tela: 360x640 px
Diagonal: ~734 px
Metade: ~367 px
Em chunks (512px cada): 0.72 chunks
+ margem de segurança: 2 chunks
```

## Determinismo: O Segredo do Mundo Consistente

### O Problema

Se gerássemos chunks com `Math.random()`, cada vez que o jogador entrasse num chunk recém-criado o conteúdo seria diferente. Voltar pra um lugar familiar mostraria uma paisagem totalmente nova. Bug visual clássico de jogos procedurais mal feitos.

### A Solução

Cada chunk usa seu próprio PRNG (`SeededRandom`), seedado a partir das coordenadas `(cx, cy)`:

```js
const seed = chunkSeed(cx, cy);
const rng = new SeededRandom(seed);
```

A função `chunkSeed` combina dois inteiros em um único valor único (Cantor pairing adaptado pra lidar com negativos). Mesmas coordenadas → mesma seed → mesmo conteúdo.

### Limitação

Determinismo da geração **não** significa que o estado do jogo é persistido. Se você abduzir uma vaca no chunk (5, 3), depois sair e voltar, a vaca volta a existir. Persistência de estado é outro problema (futuro: salvar lista de "NPCs já abduzidos" por chunk em localStorage).

## Algoritmo de Geração

Cada `Chunk.generate()` faz, em ordem:

### 1. Terreno Base

Retângulo da cor `GRASS_LIGHT` ou `GRASS_VARIANT` (50/50 chance). Variação de cor entre chunks ajuda a esconder bordas — sem isso, chunks adjacentes formariam um padrão de "grade" perceptível.

### 2. Manchas de Grama Escura

Entre 20 e 35 círculos de cor `GRASS_DARK` distribuídos aleatoriamente. Simulam moitas, arbustos ou variação de relevo vista de cima.

### 3. Feature Principal

Com base em um roll do RNG, o chunk recebe **no máximo uma** feature principal:

| Probabilidade | Feature |
|---------------|---------|
| 25%           | Estrada horizontal |
| 20%           | Lago |
| 15%           | Terra batida (fazenda) |
| 40%           | Nada (só grama) |

A separação evita que todo chunk fique "ocupado demais". 40% de chunks "vazios" cria respiro visual.

### 4. NPCs

Entre `NPCS_PER_CHUNK * 0.6` e `NPCS_PER_CHUNK * 1.4` NPCs (padrão: 5 a 11). Tipo escolhido por raridade ponderada — veja [NPC_SYSTEM.md](./NPC_SYSTEM.md).

## Continuidade Entre Chunks

### Problema das Bordas

Cada chunk é gerado independentemente. Isso significa que uma estrada pode "parar" abruptamente na borda do chunk se o vizinho não tiver estrada. Aceitável pro protótipo, mas no futuro queremos continuidade.

### Estratégias Futuras

**1. Influência de chunks vizinhos** — Ao gerar um chunk, considerar a seed dos vizinhos imediatos. Se chunk à esquerda tem estrada na coordenada Y=200, o atual também tem (com leve variação).

**2. Ruído coerente (Perlin/Simplex)** — Em vez de decidir features chunk-por-chunk, usar uma função de ruído contínua em todo o mundo. A função recebe `(worldX, worldY)` e retorna valores entre 0 e 1 que decidem o bioma. Como o ruído é contínuo, transições são suaves naturalmente.

**3. Tilemaps com auto-tiling** — Quando migrar pra tilemaps, usar regras de auto-tile (tipo Wang tiles) pra que tiles vizinhos "encaixem" visualmente.

## Performance

### Custos Atuais

- Criação de chunk: ~30-50 game objects (terreno + NPCs). Custo: ~1-3ms num celular médio.
- Destruição de chunk: rápida (Phaser destrói container em cascata).
- Update por frame: O(1) se UFO não mudou de chunk, O(25) no pior caso.

### Otimizações Implementadas

**Cache de "último chunk do UFO":** ChunkManager guarda em qual chunk o UFO estava no frame anterior. Se não mudou, pula todo o cálculo de criar/destruir chunks. Como o UFO se move suavemente, ele passa muitos frames dentro do mesmo chunk antes de mudar.

**Containers Phaser:** Todos os elementos visuais de um chunk são filhos de um `Container`. Destruir o container destrói tudo de uma vez, sem precisar iterar e remover individualmente.

### Otimizações Futuras

**Geração assíncrona:** Quebrar a geração de um chunk em vários frames pra evitar hitches. Util quando chunks ficarem mais complexos (prédios detalhados, muitos NPCs).

**Object pooling:** Em vez de destruir e recriar game objects (NPCs, manchas de grama), manter um pool e reusar. Reduz pressão no garbage collector.

**LOD (Level of Detail):** Chunks longe do UFO renderizam versão simplificada (sem manchas de grama, NPCs como pontos). Útil se aumentarmos `CHUNK_LOAD_RADIUS`.

**RenderTexture pra terreno:** Pre-renderizar o terreno do chunk numa textura única (em vez de dezenas de game objects). Render mais rápido, custo de criação maior.

## Limites Práticos

Coordenadas em JavaScript são `double` (53 bits de precisão). Considerando `CHUNK_SIZE = 512`:

- Posições precisas até ~9 × 10^15 pixels
- Em chunks: ~1.7 × 10^13 chunks em cada direção

Pra todos os efeitos práticos, **o mundo é verdadeiramente infinito**. Um jogador teria que voar por bilhões de anos pra atingir o limite de precisão.
