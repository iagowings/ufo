# Roadmap

Estado atual do projeto e direções futuras. Atualizado a cada iteração significativa.

## ✅ Concluído

### Iteração 1 — Protótipo básico
- Phaser configurado, projeto rodando
- UFO em vista lateral com luzes piscando (descartado)
- Movimento suave por touch

### Iteração 2 — Mudança de perspectiva
- Migração para vista top-down (estilo Agar.io)
- Câmera segue UFO suavemente
- NPCs como pontinhos coloridos
- Mecânica de abdução com tween de sucção
- HUD de pontuação

### Iteração 3 — Mundo infinito
- Refatoração em classes (Ufo, Npc, Chunk, ChunkManager)
- Sistema de chunks dinâmicos (load/unload baseado em proximidade)
- PRNG seedado pra geração determinística
- 8 tipos de NPCs com sistema de raridade ponderada
- Features de terreno (grama, estradas, lagos, terra batida)
- NPCs com comportamento de fuga
- Constantes centralizadas em CONFIG

### Iteração 4 — Documentação
- README principal
- GAME_DESIGN.md
- ARCHITECTURE.md
- WORLD_GENERATION.md
- NPC_SYSTEM.md
- CONFIG_REFERENCE.md
- CONVENTIONS.md
- Este ROADMAP

## 🚧 Próximas Iterações Sugeridas

### Curto prazo (1-3 sessões de trabalho)

**Polimento de gameplay:**
- [ ] Pontos variáveis por raridade do NPC abduzido
- [ ] Texto flutuante "+1", "+5" ao abduzir (visual feedback)
- [ ] Sistema de combo (abduções consecutivas em X segundos = bônus)
- [ ] Indicador visual quando NPC raro está próximo

**Visual:**
- [ ] Variedade visual de NPCs sem sprites ainda (emojis ou formas diferentes)
- [ ] Sombra do UFO no chão (efeito de altitude)
- [ ] Partículas no rastro do UFO
- [ ] Trilha de luz do raio trator durante abdução

**Sistema:**
- [ ] Persistência de pontuação máxima (localStorage)
- [ ] Tela inicial simples
- [ ] Modo "tutorial" silencioso (primeiro NPC tem seta apontando)

### Médio prazo (4-10 sessões)

**Conteúdo:**
- [ ] Biomas distintos (campo, cidade, floresta, deserto)
- [ ] Transição suave entre biomas (ruído Perlin)
- [ ] NPCs específicos por bioma
- [ ] Continuidade de features entre chunks (estradas conectadas)

**Mecânicas:**
- [ ] Sistema de combustível ou energia (gerencia tempo de sessão)
- [ ] Upgrades de UFO (raio maior, velocidade, capacidade)
- [ ] Power-ups temporários espalhados pelo mapa

**Arte:**
- [ ] Migrar de círculos pra sprites reais de pixel art
- [ ] Animações de NPCs (idle, walk, surpresa, fuga)
- [ ] Sprite do UFO com variações
- [ ] Tilemap pra terreno (em vez de primitivas)

### Longo prazo (visão final)

**Game design:**
- [ ] Sistema de Pokédex (catálogo de NPCs abduzidos)
- [ ] Conquistas
- [ ] Inimigos (militares, helicópteros)
- [ ] Boss raros (caça-fantasmas?)
- [ ] Eventos especiais (chuva de meteoros, etc.)

**Técnico:**
- [ ] Separar código em módulos (não mais arquivo único)
- [ ] Build system (Vite ou esbuild)
- [ ] Empacotar como app mobile (Capacitor)
- [ ] Otimizações: object pooling, spatial hashing
- [ ] Sistema de áudio (música ambiente, SFX)

**Distribuição:**
- [ ] Versão web pública (itch.io)
- [ ] Google Play / App Store
- [ ] Sistema de anúncios opcional

## 🔮 Ideias em Banco

Coisas que podem ou não entrar, registradas pra não esquecer:

- Modo "modo história" com missões pontuais
- Multiplayer assíncrono (rankings semanais)
- Editor de mapa próprio (jogadores criam chunks customizados)
- Skins de UFO destraváveis
- "New Game+" com modificadores
- Easter eggs em coordenadas específicas (cidade lendária em chunk -666, 1337)
- NPCs falam frases curtas quando abduzidos
- Estatísticas detalhadas (NPCs abduzidos por tipo, distância voada, tempo de jogo)

## 📐 Princípios pra Manter

Conforme o projeto cresce, manter:

1. **Acessibilidade** — Jogo continua jogável em 5 segundos com um dedo
2. **Humor** — Sem violência real, sem temas sombrios
3. **Performance** — Roda suave em celular de gama média
4. **Determinismo** — Mundo consistente, sem bugs visuais de "mundo mudando"
5. **Modularidade** — Adicionar feature nova não deve quebrar features antigas

## Como Atualizar Este Documento

Após cada iteração significativa:

1. Mover itens de "Próximas" para "Concluído"
2. Adicionar nova seção em "Concluído" com número da iteração
3. Revisar "Médio/Longo prazo" — repriorizar se necessário
4. Adicionar lições aprendidas ou bloqueios encontrados
