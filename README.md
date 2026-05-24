# UFO Abductor

Jogo mobile 2D top-down em pixel art onde o jogador controla um UFO sobrevoando a Terra, abduzindo humanos e animais. O mundo é infinito (o UFO "gira a Terra" indefinidamente), com geração procedural de terreno e NPCs.

## Status do Projeto

Em desenvolvimento — fase de protótipo. Veja [ROADMAP.md](./ROADMAP.md) para o estado atual e próximos passos.

## Stack Técnica

- **Engine:** Phaser 3.80.1
- **Linguagem:** JavaScript (vanilla, sem build step por enquanto)
- **Distribuição:** Web (HTML único), futuramente empacotado como app mobile via Capacitor ou similar

## Como Rodar

Abra o arquivo `ufo-game-v3.html` em qualquer navegador moderno. Para testar em dispositivo móvel na sua rede local, sirva o arquivo com Live Server (VSCode) ou:

```bash
python -m http.server 8000
```

E acesse `http://SEU_IP:8000` no celular.

## Estrutura da Documentação

- [GAME_DESIGN.md](./docs/GAME_DESIGN.md) — Conceito, mecânicas e visão do jogo
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) — Arquitetura do código, classes e responsabilidades
- [WORLD_GENERATION.md](./docs/WORLD_GENERATION.md) — Sistema de chunks e geração procedural
- [NPC_SYSTEM.md](./docs/NPC_SYSTEM.md) — Tipos, comportamento e expansão de NPCs
- [CONFIG_REFERENCE.md](./docs/CONFIG_REFERENCE.md) — Todas as constantes ajustáveis do jogo
- [CONVENTIONS.md](./docs/CONVENTIONS.md) — Padrões de código e nomenclatura
- [ROADMAP.md](./ROADMAP.md) — O que foi feito e o que vem a seguir

## Estrutura de Arquivos

```
ufo-abductor/
├── README.md
├── ROADMAP.md
├── ufo-game-v3.html          # protótipo atual
├── docs/
│   ├── GAME_DESIGN.md
│   ├── ARCHITECTURE.md
│   ├── WORLD_GENERATION.md
│   ├── NPC_SYSTEM.md
│   ├── CONFIG_REFERENCE.md
│   └── CONVENTIONS.md
└── assets/                   # (futuro) sprites e áudio
```

## Contato / Autor

Projeto pessoal de aprendizado em game dev.
