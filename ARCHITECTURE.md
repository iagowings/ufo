# Arquitetura do Código

Este documento descreve a estrutura geral do código, separação de responsabilidades e como as classes se relacionam.

## Visão Geral

O código é dividido em classes com responsabilidade única (SRP — Single Responsibility Principle). Cada classe sabe o mínimo necessário sobre as outras, comunicando-se por interfaces claras.

```
┌─────────────────────────────────────────────────┐
│                  MainScene                       │
│  (orquestrador — cena Phaser principal)          │
└──────┬──────────────┬──────────────┬────────────┘
       │              │              │
       ▼              ▼              ▼
   ┌───────┐    ┌──────────┐    ┌────────┐
   │  Ufo  │    │  Chunk   │    │  Npc   │
   │       │    │ Manager  │    │ (vários)│
   └───────┘    └────┬─────┘    └────────┘
                     │
                     ▼
                ┌─────────┐
                │  Chunk  │ (vários)
                └─────────┘
                     │
                     ▼
                ┌──────────────┐
                │ SeededRandom │
                └──────────────┘
```

## Classes

### `MainScene` (extends `Phaser.Scene`)

Cena principal do jogo. Responsabilidades:

- Inicializar UFO, ChunkManager e HUD
- Receber input do jogador e repassar pro UFO
- Loop de update: chamar update de UFO, ChunkManager e NPCs
- Detectar abdução (NPC dentro do raio do UFO)
- Atualizar pontuação

**Não faz:** geração de terreno, lógica de movimento detalhada, comportamento de NPC. Delega tudo.

### `Ufo`

Representa o disco voador do jogador.

**Estado:**
- `container` — agrupa partes visuais (corpo, cúpula, luzes)
- `targetX, targetY` — posição alvo (para onde o jogador apontou)
- `abductionRange` — círculo visual mostrando alcance

**Interface pública:**
- `setTarget(x, y)` — define para onde o UFO vai
- `update(delta)` — chamado todo frame; move o UFO suavemente
- `isInAbductionRange(npc)` — testa se um NPC pode ser abduzido
- `x`, `y` (getters) — posição atual

### `Npc`

Representa um humano ou animal abduzível.

**Estado:**
- `sprite` — placeholder visual (futuro: imagem real)
- `type` — referência ao tipo (id, tamanho, cor, peso de raridade)
- `isAbducted`, `isDestroyed` — flags de estado

**Interface pública:**
- `update(ufo, delta)` — chamado todo frame; foge se UFO estiver perto
- `abduct(ufo, onComplete)` — inicia animação de sucção
- `destroy()` — limpa sprite e marca como destruído
- `x`, `y` (getters) — posição atual

### `Chunk`

Um pedaço quadrado do mundo (512x512px). Contém terreno e NPCs próprios.

**Estado:**
- `cx, cy` — coordenadas do chunk no grid (não em pixels)
- `worldX, worldY` — posição em pixels no mundo
- `container` — agrupa tudo o que é "terreno" pra fácil destruição
- `npcs` — array dos NPCs gerados neste chunk
- `rng` — PRNG seedado deterministicamente

**Interface pública:**
- `generate()` — popula o chunk (chamado no construtor)
- `destroy()` — remove tudo do chunk da memória

Veja [WORLD_GENERATION.md](./WORLD_GENERATION.md) para detalhes de como o conteúdo é gerado.

### `ChunkManager`

Gerencia quais chunks estão carregados na memória.

**Estado:**
- `chunks` — Map de "cx,cy" -> Chunk
- `lastUfoChunkX, lastUfoChunkY` — cache pra evitar recálculo desnecessário

**Interface pública:**
- `update(ufoX, ufoY)` — chamado todo frame; carrega/descarrega chunks
- `getChunkCount()` — debug

**Algoritmo de update:**

1. Calcular em qual chunk o UFO está (`Math.floor(x / CHUNK_SIZE)`)
2. Se não mudou de chunk desde o último frame, retornar (otimização)
3. Determinar set de chunks que devem existir (raio CONFIG.CHUNK_LOAD_RADIUS ao redor)
4. Criar chunks faltantes
5. Destruir chunks fora do raio

### `SeededRandom`

PRNG (Pseudo-Random Number Generator) determinístico. Implementação: Mulberry32.

**Interface pública:**
- `next()` — float [0, 1)
- `range(min, max)` — float [min, max)
- `int(min, max)` — int [min, max] inclusivo
- `pick(arr)` — elemento aleatório do array
- `chance(p)` — boolean com probabilidade `p`

**Por que não Math.random?** Math.random não é seedeable. Pra geração procedural determinística (mesmo chunk = mesmo conteúdo), precisamos de controle sobre a seed.

## Fluxo de um Frame

```
1. Phaser chama MainScene.update(time, delta)
2. MainScene chama ufo.update(delta)
   └─ UFO interpola posição em direção ao alvo
3. MainScene chama chunkManager.update(ufo.x, ufo.y)
   └─ Se UFO mudou de chunk: cria/destrói chunks
   └─ Novos chunks geram seus próprios NPCs e adicionam à lista global
4. MainScene itera npcs:
   ├─ npc.update(ufo, delta) — NPC verifica se deve fugir
   └─ Se ufo.isInAbductionRange(npc): npc.abduct(...)
5. HUD atualiza
```

## Comunicação entre Classes

**Acoplamento mínimo:**

- `Ufo` não conhece `Npc` (só recebe ele em `isInAbductionRange`)
- `Npc` recebe `ufo` por parâmetro em `update` e `abduct` (não guarda referência)
- `Chunk` registra seus NPCs na lista global da cena pra que `MainScene` possa iterá-los
- `ChunkManager` não conhece detalhes internos de `Chunk` (só chama `new Chunk()` e `chunk.destroy()`)

**Callbacks pra desacoplar:**

`npc.abduct(ufo, onComplete)` recebe callback `onComplete` em vez de chamar `scene.score++` direto. Isso significa que `Npc` não depende de `MainScene`.

## Convenções de Profundidade (z-index)

Phaser usa `setDepth(n)` pra controlar ordem de renderização:

- `0` — terreno (chão, estradas, lagos)
- `1` — NPCs
- `9` — círculo de alcance do UFO
- `10` — UFO
- `100` — HUD (texto de pontuação, debug)

## O Que Não Está Aqui

Esta arquitetura ainda **não** cobre:

- Sistema de save/load (jogo não persiste estado)
- Spawning de NPCs especiais/raros
- Inimigos (helicópteros, mísseis, etc)
- Power-ups
- Áudio e música
- Menu principal e telas de game over

Esses serão adicionados em iterações futuras, idealmente cada um como sua própria classe ou módulo.
