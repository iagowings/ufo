# Game Design Document

## Conceito Central

UFO Abductor é um jogo casual mobile onde o jogador pilota um disco voador em vista top-down, atravessando um mundo infinito (estilo Agar.io) e abduzindo NPCs (humanos e animais) que aparecem no terreno. O tom é cômico — sprites engraçados, situações absurdas, sem violência explícita.

## Loop de Gameplay

1. Jogador arrasta o dedo na tela para mover o UFO
2. UFO segue o toque com movimento suave (interpolado)
3. NPCs aparecem espalhados pelo terreno conforme o jogador explora
4. Quando UFO passa por cima de um NPC (dentro do raio de abdução), o NPC é sugado
5. Pontuação acumula; NPCs raros valem mais pontos
6. Mundo continua infinitamente em todas as direções

## Pilares de Design

### 1. Acessibilidade Imediata

O jogo deve ser jogável em 5 segundos. Sem tutorial obrigatório, sem menus complexos. Um dedo, uma ação. Inspiração: Crossy Road, Flappy Bird.

### 2. Humor Visual

O carisma vem dos sprites. NPCs devem ser memoráveis e engraçados: vovó com andador, vaca surpresa olhando pra cima, fazendeiro gritando, banhista de sunga, jogger de meia-calça, cachorro latindo no UFO. O humor não vem de texto, vem da situação e do design.

### 3. Mundo Sempre Novo

Geração procedural garante que cada partida tenha "paisagens" diferentes. Mas determinística: se o jogador voltar para uma área, ela está igual (mas os NPCs já podem ter sido abduzidos).

### 4. Sessões Curtas

Ideal para sessões de 1-5 minutos. Pegar o celular na fila do mercado, abduzir umas 50 pessoas, fechar.

## Mecânicas

### Movimento

- Toque/arrasto define posição alvo
- UFO interpola suavemente até o alvo (não teleporta)
- Velocidade do movimento controlada por `UFO_FOLLOW_SPEED` (atualmente 0.06)
- Sem inércia clássica — modelo simples e responsivo

### Abdução

- Raio circular ao redor do UFO (visível como círculo azul claro)
- NPC dentro do raio é "sugado" com animação de tween (encolhe + sobe + some)
- Cada abdução = +1 ponto (futuro: pontos variáveis por raridade)

### Comportamento de NPCs

- NPCs ficam parados por padrão (ainda — futuro: vagam aleatoriamente)
- Quando UFO chega a menos de `NPC_FLEE_DISTANCE` (80px), NPC foge na direção oposta
- Velocidade de fuga: `NPC_FLEE_SPEED` (30 px/s)
- NPCs mais rápidos exigem que o jogador antecipe movimento

## Conteúdo

### Tipos de NPCs (atual)

Placeholder — círculos coloridos. Veja [NPC_SYSTEM.md](./NPC_SYSTEM.md) para a lista completa e roadmap.

### Tipos de Terreno (atual)

- Grama (base)
- Estrada (faixa horizontal cinza com linha amarela)
- Lago (elipse azul com borda de areia)
- Terra batida (retângulo marrom)

### Biomas (futuro)

- Campo rural (atual default)
- Cidade (prédios, ruas, multidão de NPCs)
- Floresta (árvores escondendo NPCs)
- Praia (banhistas em fila)
- Deserto (poucos NPCs, mas raros)
- Polo Norte (pinguins, esquimós)

## Progressão (futuro)

Nada de menus ou níveis tradicionais. Progressão emergente:

- Pontuação total acumulada
- Tipos de NPC já abduzidos (coleção tipo Pokédex)
- Conquistas situacionais ("abduza 3 vacas em 5 segundos")
- Skins de UFO destraváveis por marcos

## Monetização (longe no futuro)

Sem foco agora, mas o modelo natural seria:

- Versão grátis com anúncios entre sessões
- Versão premium sem anúncios
- Skins cosméticas opcionais

Sem pay-to-win, sem energia, sem timers. O jogo é o jogo.

## Inspirações

- **Agar.io** — vista top-down, mundo grande, "comer" coisas menores
- **Crossy Road** — humor visual, sessões curtas, mobile-first
- **Katamari Damacy** — absurdismo cômico, escalada de objetos coletados
- **Destroy All Humans!** — fantasia de UFO abduzindo humanos
