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

## Outros supermercados — visita de 2026-12-22 (só os melhores dos melhores)

Critério do dono: qualidade comprovada (adoção/avaliação/manutenção),
licença comercial limpa (MIT/CC0/CC-BY com crédito anotado), encaixe real
no CYBER LOTUS (Godot 4.8, pixel art cyberpunk, Android, animações,
cidade viva, áudio) e gratuidade de verdade. Item mediano foi cortado;
os descartados e o motivo estão no fim da seção. Nada foi baixado ainda —
é catalogação para decisão.

> ⚠️ Alerta estrutural: o repo do GitHub Pages é **público**. CC0/CC-BY
> podem ir ao repo (com crédito quando exigido). **CraftPix e packs
> "comercial mas não redistribua" NÃO podem ter arquivos-fonte commitados
> publicamente** — asset assim só entra integrado no build, fora do repo,
> ou não entra.

### itch.io

| Item | Função | Licença | Uso no CYBER LOTUS |
|---|---|---|---|
| [Pixelorama](https://orama-interactive.itch.io/pixelorama) | Editor pixel art/animação (timeline, onion skin, tags, tilemap), 4.9/5 | MIT, grátis | Pipeline principal do Kael (já instalado) |
| [Tiled](https://thorbjorn.itch.io/tiled) | Editor de mapas em camadas com objetos/propriedades, 4.9/5 | Software livre (GPL), grátis | Distritos de Velmora + importador YATI no Godot |
| [LDtk](https://deepnight.itch.io/ldtk) | Editor de níveis moderno, entidades tipadas, JSON, 4.9/5 | MIT, grátis | Alternativa ao Tiled — escolher UM como fonte da verdade |
| [Neon Sovereign — Free Cyberpunk Sidescroller Kit](https://siriusforge.itch.io/neon-sovereign-free-sidescroller-shooter-kit-16x16) | Kit sidescroller 16×16: tiles, parallax, props, carros, FX | Grátis comercial, **não é CC0** (proibido redistribuir cru) | Placeholder/referência de rua neon; redesenhar original, paleta não casa |
| [Nasha's Neon City — Tiles & Walls](https://nanasha.itch.io/nashas-neon-city-free-tiles-walls) | 306 tiles seamless 32×32 cyberpunk | Grátis comercial, **não é CC0**, proibido treinar IA | Textura de piso/parede recortada (é top-down, não sidescroller) |
| [Free Pixel Art VFX & CC0 Game SFX — knowhy](https://knowhy.itch.io/pixelartvfx-free-cc0-starter-pack) | SFX melee/parry/impacto/UI (WAV+OGG) + scripts Godot 4 de hit-stop/shake | **CC0** no ZIP inteiro | Áudio de katana/parry e game feel do combate |
| [Power Up/Down & Energy Sword SFX — Qvantor](https://qvantor.itch.io/power-up-power-down-energy-sword-sfx) | 30 SFX sci-fi: reator, campo de força, espada de energia | **CC0** | NEUROBLITZ, OSIRIS FRAME, Mantis, TITAN ligando |

Leitura honesta: no itch, ferramenta é elite; arte cyberpunk "grátis"
costuma ser sampler, isométrico/top-down ou paleta errada. Pack aqui é
placeholder/textura/referência — Kael, Nix, Roux e Velmora são originais.

### Godot Asset Library / Asset Store

A Library antiga está sendo substituída pela Asset Store (integração
completa no 4.7/4.8); preferir a Store quando o addon já migrou. Fixar
versão de tudo e testar no 4.8 antes de espalhar pela campanha.

| Addon | Função | Licença/compat. | Uso no CYBER LOTUS |
|---|---|---|---|
| [Dialogue Manager (Nathan Hoad)](https://store.godotengine.org/asset/nathanhoad/dialogue-manager/) | Diálogo ramificado com editor, tradução, debugger | MIT, Godot 4.6+, ativo (12/2026) | Nix no rádio, contratos da Roux, tutorial narrativo |
| [Phantom Camera](https://godotengine.org/asset-library/asset/1822) | Câmeras estilo Cinemachine (follow, prioridade, shake) | MIT, pré-1.0 | Follow do Kael, zoom de impacto, chefe/TITAN-09 |
| [Importality](https://godotengine.org/asset-library/asset/2025) | Importa Pixelorama/Aseprite/Krita → SpriteFrames/AnimatedSprite2D | MIT, 0.x | Ponte Pixelorama → Godot sem fatiar na mão (validar no 4.8) |
| [Beehave](https://godotengine.org/asset-library/asset?filter=Behavior+tree) | Behavior tree em GDScript com debugger visual | MIT, 4.5 | **IA padrão**: patrulha/perseguição/ataque/recuo (seguro p/ web/Android) |
| [LimboAI](https://godotengine.org/asset-library/asset/4852) | Behavior tree + state machine hierárquica em C++ | MIT, 4.6+ | Só se performance virar gargalo; GDExtension = risco em web/export. Não usar junto com Beehave |
| [YATI](https://godotengine.org/asset-library/asset/1772) | Importa mapas do Tiled (camadas, colisão, parallax) | MIT, base 4.3 | Se Tiled for o editor de Velmora |
| [LDtk Importer](https://godotengine.org/asset-library/asset/2181) | Importa .ldtk como cenas Godot | Conferir licença/versão na página | Se LDtk for o editor; alternativa segura é parse do JSON por código próprio |
| [Virtual Joystick (MarcoFazio)](https://godotengine.org/asset-library/asset/1787) | Joystick touch configurável | MIT, parado desde 2024 | Só como régua de deadzone/modos; touch próprio segue melhor |
| [Kiln Shader Kit](https://godotengine.org/asset-library/asset/5609) | 20 shaders: hit flash, hologram, glitch, CRT, dissolve | Código MIT (demo CC-BY) | Holograma da Nix, glitch do Nó Cego — medir custo no Motorola antes |
| [GUT](https://godotengine.org/asset-library/asset?max_results=100&page=0&category&godot_version&sort=updated&filter=test) | Testes unitários GDScript | MIT, versão amarrada à linha do Godot | Regressão de combate/save/IA (confirmar release p/ 4.8) |

Hitbox/hurtbox e save: **nenhum addon passou no corte** — Area2D nativo e
save próprio versionado são mais previsíveis que dependência frágil.

### Kenney (kenney.nl) — tudo CC0

A fonte mais limpa: CC0 verificado, uso comercial sem atribuição
obrigatória, manutenção ativa. Estilo genérico: serve UI/HUD/ícones/
áudio, não a arte autoral de Velmora. Recolorir para roxo/ciano sempre.

| Pack | Função | Uso no CYBER LOTUS |
|---|---|---|
| [Mobile Controls](https://kenney.nl/assets/mobile-controls) | 900 assets de controles touch/HUD (2025) | **Topo p/ Android**: botões virtuais, joystick, HUD touch |
| [UI Pack - Sci-Fi](https://kenney.nl/assets/ui-pack-sci-fi) | 130 botões/painéis/sliders sci-fi | Base de painéis do HUD/menus, com skin própria |
| [UI Pack](https://kenney.nl/assets/ui-pack) | 430 assets de UI neutra | Configurações/inventário (telas secundárias) |
| [Input Prompts](https://kenney.nl/assets/input-prompts) | 1.500+ ícones teclado/gamepad/touch | Tutorial integrado e prompts (extrair só os usados) |
| [Game Icons](https://kenney.nl/assets/game-icons) | Ícones de sistema | Menu/sistema |
| [Ranks Pack](https://kenney.nl/assets/ranks-pack) | 70 medalhas/ranks | Rankings D/C/A/S/P e resultado de missão |
| [Interface Sounds](https://kenney.nl/assets/interface-sounds) | SFX de interface | Menu/HUD (normalizar volume) |
| [Sci-fi Sounds](https://kenney.nl/assets/sci-fi-sounds) | 70 sons sci-fi | NEUROBLITZ, hack, portas, drones |
| [Digital Audio](https://kenney.nl/assets/digital-audio) | 60 sons digitais/laser | Terminais, Nó Cego, UI diegética |
| [Kenney Fonts](https://kenney.nl/assets/kenney-fonts) | 11 fontes pixel/display | HUD/títulos (testar acentos pt-BR) |

Não comprar o bundle "All-in-1": é só conveniência, os packs são grátis.

### OpenGameArt (opengameart.org) — garimpo com licença por item

Só CC0 e CC-BY com crédito anotado. CC-BY-SA/GPL/NC estão fora:
share-alike/copyleft contamina a arte derivada e NC proíbe uso comercial.

| Item | Função | Licença | Uso no CYBER LOTUS |
|---|---|---|---|
| [Warped City (ansimuz)](https://opengameart.org/content/warped-city) | Pack cyberpunk: tileset 16×16, parallax 3 camadas, props, veículos | **CC0** (arte); música de outro autor exige crédito separado | Referência de composição/parallax e props de rua; nunca o personagem como Kael |
| [Warped City 2 (ansimuz)](https://opengameart.org/content/warped-city-2) | Continuação com parallax em loop perfeito | **CC0** | Segundo distrito/rua neon (zip 28,6 MB: extrair só o usado) |
| [Cyberpunk Street Environment (ansimuz)](https://opengameart.org/content/cyberpunk-street-environment) | Rua cyberpunk em 3 camadas de parallax | **CC-BY 3.0** — crédito "by ansimuz.com" obrigatório | Fundo de rua chuvosa/neon de referência ou camada distante |
| [Cyberpunk noir tileset (Sevarihk)](https://opengameart.org/content/cyberpunk-noir-tileset) | Tileset cidade cyberpunk 32×32 | CC-BY 4.0 (reconfirmar na página antes de baixar) | Becos/noir na escala 32×32 |
| [60 CC0 Sci-Fi SFX (rubberduck)](https://opengameart.org/content/60-cc0-sci-fi-sfx) + [50 CC0 Sci-Fi SFX](https://opengameart.org/content/50-cc0-sci-fi-sfx) | 110 SFX sci-fi | **CC0** | Lasers/impactos/alarmes/hack, curando um a um |

### Lospec (lospec.com) — régua de cor e ferramentas

Paleta é referência de cor para a arte original (creditar o autor por
cortesia; não redistribuir o arquivo como nosso).

| Paleta | Cores | Uso no CYBER LOTUS |
|---|---|---|
| [Neon Pulse 8](https://lospec.com/palette-list/neon-pulse-8) | 8 | **Paleta-mãe candidata de Velmora**: roxo quase-preto → magenta + ciano; trocar o verde tóxico por vermelho de alerta |
| [Cyberpunk Neons](https://lospec.com/palette-list/cyberpunk-neons) | 11 | Paleta de trabalho p/ sprites com mais respiro |
| [Gorge-36](https://lospec.com/palette-list/gorge-36) | 36 | Reserva p/ distritos diurnos/NPCs, com disciplina |
| [Ink-Crimson](https://lospec.com/palette-list/tag/cyberpunk) | 10 | Distrito/chefe com acento vermelho sobre azul-noite |

Ferramentas listadas que sobrevivem ao filtro: **Pixelorama** (oficial do
pipeline), **voidsprite** (conferir animação/tileset), **Simple Pixel Art
Editor** (exporta TileSet Godot 4/Tiled, auto-tile) e **PixiEditor**
(efeitos neon pontuais) — todas grátis/open source, via
https://lospec.com/software/medium:pixel-art/category:editors

### CraftPix (craftpix.net/freebies) — arte pronta, licença traiçoeira

Licença própria de freebie (https://craftpix.net/file-licenses/): uso
comercial e venda do jogo permitidos, atribuição não exigida, pode
modificar — mas **proibido redistribuir arquivos-fonte** (repo público!),
proibido uso para treinar/testar IA. Só entra com fonte fora do repo.

| Item | Função | Uso no CYBER LOTUS |
|---|---|---|
| [Free GUI for Cyberpunk Pixel Art](https://craftpix.net/freebies/free-gui-for-cyberpunk-pixel-art/) | GUI cyberpunk completa: molduras, barras, botões, ícones | HUD, barras de vida/NEUROBLITZ, árvore de implantes |
| [Free Townspeople Cyberpunk](https://craftpix.net/freebies/free-townspeople-cyberpunk-pixel-art/) | 12 NPCs idle/walk/special (48px) | **Cidade viva**: cidadãos de fundo (testar escala vs. Kael) |
| [Free 3 Cyberpunk Characters](https://craftpix.net/freebies/free-3-cyberpunk-characters-pixel-art/) | 3 personagens jogáveis | Referência de pose/NPC — nunca substituir Kael/Nix/Roux |
| [Free Extra Animations](https://craftpix.net/freebies/free-extra-animations-for-cyberpunk-characters/) | Dash, hang, fall, talk, sit, walk+attack | Régua de poses p/ parkour/idle vivo; animação final é autoral |
| [Free City Enemies](https://craftpix.net/freebies/free-city-enemies-pixel-art-sprite-sheets/) | Inimigos urbanos em sheets | Capangas/Farm Zone provisórios, recoloridos p/ Velmora |
| [Free Drones Pack](https://craftpix.net/freebies/free-drones-pack-pixel-art/) | Drones pixel art | Drones Vanthra de patrulha |
| [Free Cyberpunk Energy Items](https://craftpix.net/freebies/free-cyberpunk-energy-items-512x512-icon-pack/) | Ícones 512×512 de energia/módulos | Implantes/ARK/inventário (reduzir p/ 64–128px) |
| [Free Guns for Cyberpunk Characters](https://craftpix.net/freebies/free-guns-for-cyberpunk-characters-pixel-art/) | Armas pixel art | Armas dos inimigos (Kael é katana/Mantis/Gorilla) |

### Freesound e Pixabay — áudio

- **Freesound** (https://freesound.org/help/faq/) — **fonte nº 1** de
  ambiência/SFX: chuva, cidade noturna, hum de neon, passos em poça,
  impactos. Licença **por arquivo**: só **CC0** e **CC BY 4.0** (com
  crédito registrado título/autor/URL/licença); **CC BY-NC e Sampling+
  proibidos**. Grátis, conta gratuita exigida p/ baixar o original.
  Armadilha: Content ID do YouTube pode gerar claim em trailer mesmo com
  uso legal — guardar prova e disputar.
- **Pixabay** (https://pixabay.com/service/license-summary/ — leitura
  direta bloqueada nesta rodada, reconfirmar antes de baixar) — só para
  **música synthwave/cyberpunk**, faixa a faixa. Licença própria (não é
  CC0): comercial permitido, crédito não exigido, proibido vender o
  arquivo isolado ou usar como marca. Guardar URL/prova e certificado
  quando houver. Abaixo do Freesound na régua de licença limpa.

### Google Fonts — kit fechado (todas SIL OFL 1.1)

Uso comercial livre, embutir no projeto com `OFL.txt` ao lado (não vender
o arquivo da fonte isolado; crédito na tela não exigido). Subset
latin+latin-ext p/ pt-BR e peso.

| Fonte | Papel | Link |
|---|---|---|
| Rajdhani | HUD, rótulos, botões, menus | https://fonts.google.com/specimen/Rajdhani |
| Chakra Petch | Diálogo/UI principal (tem itálico) | https://fonts.google.com/specimen/Chakra+Petch |
| Oxanium | Números: ARK, dano, ranking, timers | https://fonts.google.com/specimen/Oxanium |
| Orbitron | **Só logo/título** (só latin, sem latin-ext) | https://fonts.google.com/specimen/Orbitron |

Reserva: Exo 2 (texto longo/lore), só se o jogo ganhar muita leitura.

### Sites oficiais — engines e ferramentas

| Ferramenta | Licença/custo | Veredito p/ CYBER LOTUS |
|---|---|---|
| [Defold](https://defold.com/) | Defold License (source-available), grátis sem royalties | Benchmark de tamanho Android/web e plano B teórico; **não migrar** do Godot |
| [Krita](https://krita.org/en/about/license/) | GPL v3 no programa; arte criada é 100% do dono | **Uso real**: concept, fundos, correção de sheets, frames intermediários (complementa o Pixelorama) |
| [GDevelop](https://www.gdevelop.app/) | MIT; serviços freemium (builds em nuvem limitadas) | Referência de UX/prototipagem; não é destino de RPG de ação técnico |
| [KAPLAY](https://github.com/kaplayjs/kaplay) | MIT, grátis | Biblioteca web jovem, sem export Android próprio; no máximo protótipo descartável |

### ❌ Descartados — e por quê

- **Aseprite** (itch/Steam, ~US$ 20) — excelente, mas pago; Pixelorama cobre.
- **Neon City Kit (Mekai)** — freemium isométrico: grátis é fração do kit.
- **Pixel UI Pack "Free/CC0"** que na página cobra US$ 0.89 — freemium disfarçado.
- **Samplers de packs pagos** (fantasia/cozy, 29 sprites de 17 packs) — não resolvem cyberpunk.
- **Dialogic** — alpha/instável frente ao Dialogue Manager em produção.
- **Importers da era Godot 3 / save "Lite" / shader GPL antigo (CRT-Geom)** — abandonado, corte de produto pago ou licença errada.
- **Kenney top-down/fantasia** (Tiny City, Adventure UI) — qualidade boa, encaixe zero em Velmora lateral.
- **OpenGameArt CC-BY-SA/GPL/NC e coleções de licença mista** — risco jurídico sem necessidade.
- **Piskel** (desenvolvimento parado), **LibreSprite** (inferior ao Pixelorama), editores pagos da lista do Lospec.
- **CraftPix premium/assinatura e qualquer uso que exponha o fonte** — proibido pela licença.
- **Freesound NC/Sampling+ e kits de SFX pagos** — licença não-comercial ou custo.
- **Michroma/Audiowide/Share Tech Mono** — um peso só, largas ou sem latin-ext; fora do kit de fontes.
- **ct.js** — Android não é export de primeira classe, comunidade pequena.
- **DragonBones/LoongBones** — editor virou SaaS freemium (sem salvar/exportar sem pagar) e rig esquelético briga com pixel art quadro a quadro; Skeleton2D nativo cobre o pontual.

### 🛒 Carrinho de compras — integrar/baixar primeiro

1. **Importality** (Godot, MIT) — ponte Pixelorama → SpriteFrames; ataca direto a dor das animações do Kael. Validar no 4.8 com uma sheet real.
2. **Dialogue Manager** (Godot, MIT) — Nix/Roux/tutorial narrativo com manutenção ativa.
3. **Phantom Camera** (Godot, MIT) — câmera de combate/chefe sem código na mão; fixar versão.
4. **Beehave** (Godot, MIT) — IA de inimigos/chefes em GDScript seguro p/ Android/web.
5. **Tiled + YATI** *ou* **LDtk + importador/JSON próprio** — escolher UM editor de distritos e parar de improvisar layout.
6. **Kenney Mobile Controls + UI Pack - Sci-Fi** (CC0) — touch/HUD Android sem risco jurídico, recoloridos p/ Velmora.
7. **SFX CC0 knowhy + Qvantor** (itch) e **Kenney Sci-fi/Interface Sounds** — katana/parry/NEUROBLITZ com licença limpa.
8. **Freesound CC0/CC-BY** — chuva/cidade viva de Velmora, com créditos registrados.
9. **Fontes Rajdhani + Chakra Petch + Oxanium + Orbitron** (OFL) — kit tipográfico fechado, embutido no projeto.
10. **Lospec Neon Pulse 8** — paleta-mãe de Velmora como régua de cor da arte original.
11. **Krita** — produção de fundos/concept/frames ao lado do Pixelorama.
12. **CraftPix GUI + Townspeople** — só se o fonte ficar fora do repo público; senão, referência e desenho autoral.
