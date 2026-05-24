# Sistema de NPCs

Este documento descreve os tipos de NPCs existentes, seu comportamento, e como adicionar novos.

## Estado Atual

Todos os NPCs são círculos coloridos (placeholders). A estrutura está pronta para receber sprites reais.

## Estrutura de um Tipo de NPC

Definido em `NPC_TYPES`:

```js
{
  id: 'human_red',     // identificador único
  color: 0xff6666,     // cor do placeholder (futuro: sprite key)
  size: 5,             // raio do círculo (futuro: hitbox)
  weight: 3,           // peso de raridade (maior = mais comum)
}
```

## Tipos Atuais

| ID            | Cor       | Tamanho | Peso | Descrição planejada |
|---------------|-----------|---------|------|---------------------|
| human_red     | Vermelho  | 5       | 3    | Pessoa com camiseta vermelha |
| human_blue    | Azul      | 5       | 3    | Pessoa com camiseta azul |
| human_yellow  | Amarelo   | 5       | 2    | Pessoa com capacete (operário?) |
| cow           | Branco    | 7       | 2    | Vaca (com manchas pretas) |
| sheep         | Off-white | 6       | 2    | Ovelha |
| chicken       | Laranja   | 3       | 4    | Galinha (pequena e comum) |
| dog           | Marrom    | 4       | 2    | Cachorro |
| cat           | Preto     | 4       | 1    | Gato (raro) |

Soma dos pesos: 19. Probabilidade de cada tipo = peso / 19.

## Sistema de Raridade

`pickNpcType(rng)` usa amostragem ponderada:

1. Soma todos os pesos
2. Sorteia um número entre 0 e a soma
3. Itera os tipos subtraindo o peso até zerar
4. Retorna o tipo onde parou

NPCs raros (peso baixo) são naturalmente mais valiosos visualmente, e no futuro darão mais pontos.

## Comportamento

### Estado Idle

Por padrão, NPCs ficam parados. Implementação atual minimalista.

**Futuro:** vaguear aleatoriamente em pequenos raios, animações de "andar".

### Estado Fugindo

Quando UFO se aproxima a menos de `NPC_FLEE_DISTANCE` (80px):

1. Calcula ângulo do UFO até o NPC
2. Move o NPC nessa direção (afastando-se) com velocidade `NPC_FLEE_SPEED`
3. Movimento contínuo enquanto UFO estiver próximo

**Limitações:**
- NPCs podem fugir pra fora do chunk (sem efeito visual ruim, mas conceitualmente estranho)
- Sem pathfinding (atravessam estradas e lagos sem distinção)

### Estado Abduzido

Quando entra no raio do UFO:

1. `isAbducted = true` (não recebe mais updates de comportamento)
2. Tween: posição alvo = UFO, escala = 0, alpha = 0, duração 400ms
3. Ao completar: destrói sprite e dispara callback `onComplete`

## Roadmap de NPCs

### Curto Prazo (próximas iterações de código)

**Comportamentos variados:**
- Vagar idle (todos)
- Pulinhos (galinha, gato)
- Andar em grupo (ovelhas, vacas)
- Dormir parado (gato — mais difícil de pegar de surpresa, ou mais fácil?)

**Reações visuais:**
- "!" aparece acima do NPC quando começa a fugir
- "?" se UFO passa perto mas não dentro do raio
- Animação de surpresa quando abduzido

### Médio Prazo (quando tivermos sprites)

**Humanos:**
- Vovó com andador (lenta, ponto fácil)
- Jogger (rápido, foge eficientemente)
- Banhista de sunga (só perto de lagos/praias)
- Fazendeiro com forcado (foge mais devagar)
- Cientista de jaleco (raro, pontos altos)
- Padre, freira (humor situacional)
- Cosplayer (ainda mais raro)

**Animais:**
- Vaca clássica
- Ovelha
- Galinha
- Cachorro
- Gato
- Cavalo (corre rápido)
- Porco
- Pinguim (só em biomas frios)
- Camelo (só em biomas de deserto)

**Veículos (futuro):**
- Carros nas estradas (movem sozinhos, valem mais pontos, mais difíceis de pegar)
- Tratores em fazendas
- Barcos em lagos grandes

### Longo Prazo

**NPCs especiais raros (tipo Pokémon raros):**
- Bigfoot (aparece 1 a cada milhares de chunks)
- Elvis (referência cultural)
- Outro UFO menor (referência meta)

**NPCs hostis:**
- Militar com bazuca (atira no UFO)
- Helicóptero (persegue)
- Caçador de OVNIs com rede

## Como Adicionar um Novo Tipo

### Etapa 1: Definir no array

```js
const NPC_TYPES = [
  // ... existentes ...
  {
    id: 'farmer',
    color: 0x884400,  // marrom (placeholder)
    size: 6,
    weight: 2,
  },
];
```

### Etapa 2: (Opcional) Comportamento Especial

Se o NPC tiver lógica única (ex: fazendeiro foge mais devagar), adicionar na classe `Npc.update()`:

```js
update(ufo, delta) {
  if (this.isAbducted || this.isDestroyed) return;
  const dist = Phaser.Math.Distance.Between(/*...*/);

  if (dist < CONFIG.NPC_FLEE_DISTANCE) {
    let speed = CONFIG.NPC_FLEE_SPEED;
    if (this.type.id === 'farmer') speed *= 0.5;  // mais lento
    if (this.type.id === 'jogger') speed *= 1.8;  // mais rápido
    // ... resto do movimento ...
  }
}
```

### Etapa 3: (Futuro) Sprite

Quando tivermos assets:

```js
{
  id: 'farmer',
  spriteKey: 'npc_farmer',  // chave do sprite carregado em preload
  size: 6,
  weight: 2,
}
```

E em `Npc` constructor:

```js
this.sprite = scene.add.sprite(x, y, type.spriteKey);
```

## Considerações Técnicas

### Performance com Muitos NPCs

Em testes informais, ~200 NPCs simultâneos rodam suavemente em celular médio. Como cada chunk tem ~8 NPCs e mantemos 25 chunks, isso dá ~200 NPCs no pior caso.

Se aumentarmos NPCS_PER_CHUNK ou CHUNK_LOAD_RADIUS, considerar:

1. Spatial hashing pra detecção de abdução (em vez de iterar todos)
2. Atualizar comportamento de NPCs distantes em menor frequência (a cada 3 frames)
3. Object pooling

### Diferenciação Visual

Como todos os tipos são círculos placeholder, fica difícil distinguir tipos. Melhorias possíveis sem sprites ainda:

- Texto de 1 emoji acima do círculo (🐮 para vaca, 🐔 para galinha)
- Formas diferentes (`add.triangle` pra um, `add.star` pra outro)
- Padrões de cor mais distintos
