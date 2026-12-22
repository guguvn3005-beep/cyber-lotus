# CYBER LOTUS — Ferramentas humanas (open source) para jogos 2D

Pesquisa feita em 2026-12-22 a pedido do dono do projeto: usar ferramentas
criadas por humanos no GitHub, não depender só de IA. Critério: licença
permissiva ou gratuita, manutenção ativa e utilidade direta para um jogo de
ação 2D em pixel art (linha web atual + destino Godot Android).

## Engine e runtime

| Ferramenta | Licença | Para que serve no CYBER LOTUS |
|---|---|---|
| [Godot](https://github.com/godotengine/godot) | MIT | Engine de destino: 2D de verdade (não é 3D adaptado), cenas/nós, física 2D, tilemaps, animação, exporta Android/web, sem royalties. |
| [Phaser](https://github.com/phaserjs/phaser) | MIT | Framework 2D web completo (input, física, tweens, partículas, tilemaps). Referência para a linha web atual; atenção: a linha atual é a v4, diferente dos tutoriais de v3. |
| [PixiJS](https://github.com/pixijs/pixijs) | MIT | Renderizador 2D WebGL/WebGPU puro: teto de desempenho para partículas/filtros a 60fps no navegador. |

## Pixel art e animação de sprites

| Ferramenta | Licença | Para que serve |
|---|---|---|
| [Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | MIT | Editor de pixel art feito em Godot: timeline de animação com onion skin e tags de frame, camadas de tilemap com autotiling exportando para TileSet do Godot, importa .aseprite/.psd/.piskel. É a alternativa gratuita mantida ao Aseprite. |
| [Aseprite](https://github.com/aseprite/aseprite) | Pago (~US$ 20; fonte disponível) | Padrão da indústria para sprite/animação pixel art. Não é gratuito: só entra se o dono decidir comprar. |
| Piskel | Apache-2.0 | Editor de pixel art/animação no navegador, sem instalar; bom para rascunho rápido de sprite. |
| LibreSprite | GPL | Fork antigo do Aseprite; hoje é plano B, manutenção fraca. |

## Cenários e tilemaps (nível)

| Ferramenta | Licença | Para que serve |
|---|---|---|
| [LDtk](https://github.com/deepnight/ldtk) | MIT | Editor de níveis 2D do criador de Dead Cells: entidades tipadas, regras de auto-tiling, enums; JSON com loaders oficiais. Combina com a referência de qualidade do projeto. |
| [Tiled](https://github.com/mapeditor/tiled) | GPL (editor) / formato livre | Editor de tilemap veterano: camadas ilimitadas, camadas de objetos com propriedades, exporta TMX/JSON; mapas feitos nele são nossos. Importadores para Godot e praticamente tudo. |

## Addons do Godot (quando migrar)

| Addon | Licença | Para que serve |
|---|---|---|
| Dialogic 2 | MIT | Diálogos/cutscenes: personagens, retratos, timelines ramificadas, save/load. Ainda alpha: fixar versão. Alternativa leve: Dialogue Manager (texto ramificado). |
| Phantom Camera | MIT | Câmeras virtuais estilo Cinemachine para Camera2D: follow, enquadramento, blends e prioridades sem código de câmera na mão. |
| LimboAI | MIT | Máquinas de estado hierárquicas + behavior trees com editor visual: IA de inimigos/NPCs (patrulha, perseguição, combate, recuo). Alternativa GDScript pura: Beehave. |
| Godot State Charts | MIT | State charts hierárquicos: estados aninhados/paralelos para movimentação × combate sem explosão de estados. |
| Aseprite Wizard | MIT | Importa .aseprite gerando SpriteFrames/AnimationPlayer a partir das tags (idle, run, attack...). |
| GUT / gdUnit4 | MIT | Testes automatizados no Godot: travar regressão de combate/save antes de publicar. |
| [awesome-godot](https://github.com/godotengine/awesome-godot) | — | Diretório curado oficial de plugins/scripts da comunidade. |

## Áudio

| Ferramenta | Licença | Para que serve |
|---|---|---|
| jsfxr / ChipTone | MIT / saída CC0 | Geradores de SFX retrô no navegador: impacto, salto, interface em segundos, sem licença pendente. |
| LMMS | GPL | DAW gratuita para compor a trilha cyberpunk. |
| Audacity | GPL | Editar, normalizar e converter SFX/ambiente (chuva, cidade). |
| BeepBox | MIT | Chiptune no navegador para esboço rápido de loop. |
| Kenney (áudio) | CC0 | Pacotes de SFX (impacto, interface, sci-fi) em domínio público, uso comercial livre. |

## Assets e referência (com licença limpa)

| Fonte | Licença | Cuidado |
|---|---|---|
| Kenney.nl | CC0 | Sprites/UI/áudio em domínio público. Bom para placeholder legal; arte final continua original nossa. |
| Lospec | — | Paletas de pixel art e tutoriais; referência de cor, não asset para embutir. |
| OpenGameArt / Freesound | Mista por item | Só usar filtrando CC0 e registrando a origem; nunca assumir que "grátis" = livre. |

## Versionamento

- **Git + GitHub** (já é nosso fluxo) e **Git LFS** quando sprites/áudio
  binários crescerem — a cota gratuita de LFS é pequena, vigiar uso.
- **GitHub Actions** para checagens automáticas antes de publicar.

## Regras de uso no projeto

1. Ferramenta entra com licença registrada aqui; asset de terceiro só CC0
   ou com licença anotada e crédito quando exigido.
2. Nada de asset/personagem/nome de outro jogo (Sky Dust, Dead Cells,
   Cyberpunk etc.) — ferramenta e técnica sim, conteúdo alheio não.
3. Addon do Godot sempre com versão fixada no repositório; conferir
   compatibilidade com a versão do editor antes de atualizar.
4. A arte final do Kael/Velmora continua original do projeto; ferramenta
   humana serve para produzir e organizar melhor, não para substituir a
   identidade.
