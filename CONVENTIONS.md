# Convenções de Código

Padrões adotados no projeto para manter consistência conforme o código cresce.

## Nomenclatura

### Classes

`PascalCase`. Substantivos no singular.

```js
class Ufo { }
class ChunkManager { }
class SeededRandom { }
```

### Métodos e funções

`camelCase`. Verbos pra ações, substantivos pra getters.

```js
update()
abductNpc()
generateTerrain()
isInAbductionRange()
```

### Variáveis

`camelCase`. Descritivas, sem abreviações ambíguas.

```js
const ufoChunkX = ...     // bom
const ucx = ...           // ruim — abreviação críptica
const x = ...             // ok em escopo curto (ex: dentro de loop)
```

### Constantes

`SCREAMING_SNAKE_CASE` para constantes verdadeiramente fixas.

```js
const CONFIG = { ... }
const NPC_TYPES = [ ... ]
CONFIG.CHUNK_SIZE
```

### Propriedades privadas

Sem convenção forçada (JS não tem private real), mas evitar acessar propriedades "internas" de outras classes. Se precisar, criar getter explícito.

```js
// Em vez de:
ufo.container.x

// Preferir:
ufo.x  // getter público
```

## Estrutura de Classe

Ordem dos métodos:

1. `constructor`
2. Getters (`get x()`, `get y()`)
3. Métodos públicos principais (em ordem de uso típica)
4. Métodos auxiliares/privados
5. `destroy` / cleanup

## Comentários

### Quando comentar

- Explicar **por quê**, não **o quê**
- Algoritmos não óbvios (PRNG, geração procedural)
- Decisões de design importantes
- Hacks ou workarounds (com referência ao bug que causou)

### Quando não comentar

- Código auto-explicativo (`ufo.x = pointer.x` não precisa de comentário)
- Comentários que repetem o código em português

```js
// Ruim:
this.score++;  // incrementa a pontuação

// Bom:
this.score++;
// Combos rápidos darão bônus quando implementarmos sistema de combo
```

### Estilo

- Linha única: `// comentário`
- Bloco: `/* ... */` apenas para JSDoc ou comentários muito longos
- Banner (separador de seções): `// ═══════════` (estética, não obrigatório)

## Formatação

### Indentação

2 espaços. Sem tabs.

### Strings

Aspas simples por padrão. Backticks pra template literals.

```js
const id = 'human_red';
const msg = `Abduzidos: ${this.score}`;
```

### Ponto e vírgula

Sempre. Não confiar em ASI (Automatic Semicolon Insertion).

### Chaves

Mesma linha do statement.

```js
// Bom:
if (condition) {
  doStuff();
}

// Evitar:
if (condition)
{
  doStuff();
}
```

### Comprimento de linha

Tentar ficar abaixo de 100 caracteres. Quebrar argumentos longos:

```js
this.cameras.main.startFollow(
  this.ufo.container,
  true,
  CONFIG.CAMERA_LERP,
  CONFIG.CAMERA_LERP
);
```

## Padrões Específicos do Projeto

### Não usar `Math.random()`

Para qualquer coisa relacionada a geração de mundo. Sempre usar `SeededRandom` com seed determinística.

Math.random é aceitável para:
- Efeitos visuais não-críticos (variação de brilho em luzes, partículas)
- Sons aleatórios entre uma lista

### Coordenadas: mundo vs. tela

- "World coordinates" = posição no mundo do jogo (qualquer valor)
- "Screen coordinates" = posição na tela do dispositivo

Conversão:
```js
// Tela → Mundo:
const worldPoint = this.cameras.main.getWorldPoint(pointer.x, pointer.y);

// Mundo → Tela (raramente preciso):
const screenX = worldX - this.cameras.main.scrollX;
```

HUD usa `setScrollFactor(0)` para ignorar movimento da câmera.

### `setDepth` para z-order

Sempre setar `depth` em game objects pra garantir ordem de renderização. Não confiar em ordem de criação.

Valores padronizados (ver ARCHITECTURE.md): 0 terreno, 1 NPCs, 9-10 UFO, 100 HUD.

### Cleanup

Toda classe que cria game objects deve ter `destroy()` que limpa eles. Evitar memory leaks em jogos com chunks dinâmicos é crucial.

## Quando Refatorar

Sinais de que uma classe está fazendo demais:

- Mais de ~200 linhas
- Mistura responsabilidades não relacionadas (ex: input + render + audio)
- Métodos com muitos parâmetros (>4)
- Comentários do tipo "// agora a parte de X"

Quando notar, considerar extrair pra nova classe.

## Git (quando aplicável)

### Mensagens de commit

Formato sugerido:

```
[area] descrição curta no infinitivo

Detalhes opcionais sobre o porquê.
```

Exemplos:
```
[chunks] otimizar destruição evitando iteração desnecessária
[npc] adicionar comportamento de fuga
[config] ajustar UFO_FOLLOW_SPEED de 0.08 pra 0.06
[docs] criar GAME_DESIGN.md
```

### Branches

`main` sempre funcional. Features em branches separadas se for mudança grande.

## Versionamento de Arquivos

Enquanto não há build system, arquivos HTML têm sufixo de versão (`v1`, `v2`, `v3`). Vai sumir quando migrarmos pra módulos JS separados em pastas.
