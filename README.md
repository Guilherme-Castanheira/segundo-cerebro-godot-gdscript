# Segundo Cérebro — Godot 4.x com GDScript

## Tema e Objetivo
Este repositório documenta um **segundo cérebro** criado no NotebookLM (Gemini Notebook) para guiar quem já conhece lógica de programação a aprender **Godot 4.x com GDScript** do zero até conseguir desenvolver um jogo completo em 2D por conta própria.

## Link do Notebook Compartilhado
- **Acesse o caderno no NotebookLM:** https://notebook.google.com/notebook/0095b0b5-6264-4f08-b57a-1baff7a211c8

## Fontes Utilizadas
Todas as fontes foram extraídas diretamente do repositório oficial da documentação da Godot (`godot-docs`, arquivos `.rst`), consolidadas em Markdown e **limpas de blocos/referências a C#/.NET** para manter o foco exclusivo em GDScript e preservar o limite de fontes do caderno.

| Arquivo | Seções Originais Cobertas | Por que confio nessa fonte |
| :--- | :--- | :--- |
| `fontes/godot_getting_started_introduction.md` | `introduction_to_godot`, `learn_to_code_with_gdscript`, `key_concepts_overview`, `first_look_at_the_editor`, `learning_new_features`, `godot_design_philosophy` | Documentação oficial da Godot Foundation/comunidade, atualizada para a série 4.x. |
| `fontes/godot_getting_started_step_by_step.md` | `nodes_and_scenes`, `instancing`, `scripting_languages`, `scripting_first_script`, `scripting_player_input`, `signals` | Base oficial de arquitetura (nós, cenas, instanciação e sinais) diretamente dos mantenedores da engine. |
| `fontes/godot_getting_started_your_first_2d_game.md` | `01.project_setup` até `07.finishing-up` (*Dodge the Creeps!*) | Tutorial oficial ponta a ponta que valida a construção de um jogo 2D completo na Godot 4.x. |
| `fontes/gdscript_documentacao_completa.md` | `gdscript_basics`, `gdscript_advanced`, `gdscript_exports`, `gdscript_documentation_comments`, `gdscript_styleguide`, `static_typing`, `warning_system`, `gdscript_format_string` | Referência técnica oficial e completa da linguagem GDScript, tipagem estática e guia de estilo. |

> **Nota de curadoria:** Como o NotebookLM trabalha melhor sobre texto e código, as imagens do editor foram omitidas na conversão e os exemplos em C#/.NET foram removidos manualmente para evitar ruído nas respostas.

## Diretriz de Comportamento (Instrução ao NotebookLM)
> "Seja um segundo cérebro para guiar o usuário a aprender a usar o Godot 4.x com GDScript (não use C#/.NET) do zero até conseguir fazer um jogo completo em 2D por conta própria. Assuma que o usuário conhece lógica de programação, foque em explicar as arquiteturas, as ferramentas e como usá-las, e evite explicar conceitos básicos de lógica, a não ser que seja pedido explicitamente."

## Perguntas Feitas, Respostas e Fontes
*(Substitua pelos exemplos reais do seu chat, mantendo sempre a fonte exata que o NotebookLM citou.)*

### Pergunta 1
**Pergunta:** "acabei de instalar e abrir a engine godot, por onde devo começar o meu desenvolvimento do jogo teste dodge the creeps?"  
**Resumo da resposta:** O notebook orientou começar pela anatomia do editor (`Project Manager`, docks `Scene`, `FileSystem` e `Inspector`, telas `2D`/`Script` e ajuda com `F1`/`Ctrl+Clique`), configurar o projeto e a janela retrato (`480x720`, `canvas_items`, `keep`) com os assets em `res://`, entender a arquitetura modular em cenas/nós/sinais (`Player`, `Mob`, `HUD` e `Main`) e seguir o roteiro em 6 etapas até a finalização com `ColorRect`, áudio e atalho.  
**Fontes citadas:** `godot_getting_started_introduction.md`, `godot_getting_started_step_by_step.md` e `godot_getting_started_your_first_2d_game.md` (conforme numeração `[1]`–`[13]` no chat).  
**Evidência:**  
![Print do chat 1](evidencias/pergunta-1-citacao-a.png)
![Print do chat 1](evidencias/pergunta-1-citacao-b.png)

### Pergunta 2
**Pergunta:** "como faço para integrar as cenas à cena principal?"  
**Resumo da resposta:** O notebook explicou a integração na cena `Main` (`main.tscn`) combinando instanciação estática via editor (`Player` e `HUD`), instanciação dinâmica via código (`@export var mob_scene: PackedScene`, `.instantiate()` e `add_child(mob)` para `Mob`) e comunicação desacoplada por sinais (`hit` → `game_over()`, `start_game` → `new_game()`, `timeout()` dos timers), além da limpeza de inimigos com `get_tree().call_group("mobs", "queue_free")` e da definição de `main.tscn` como cena principal.  
**Fontes citadas:** `godot_getting_started_your_first_2d_game.md` e `godot_getting_started_step_by_step.md` (conforme numeração `[1]`–`[12]` no chat).  
**Evidência:**  
![Print do chat 2](evidencias/pergunta-2-citacao.png)

### Pergunta 3
**Pergunta:** "como integro sinais e cenas?"  
**Resumo da resposta:** O notebook consolidou o fluxo modular entre cenas (`.tscn`) e sinais (padrão Observer, tipos de primeira classe no Godot 4.0): criar e emitir sinais customizados com `.emit()`, conectar pelo editor em cenas fixas ou por `.connect()` em instâncias dinâmicas, usar `.bind()` para argumentos extras e `await` para esperas assíncronas (como `$MessageTimer.timeout`).  
**Fontes citadas:** `godot_getting_started_step_by_step.md`, `godot_getting_started_your_first_2d_game.md` e `gdscript_documentacao_completa.md` (conforme numeração `[1]`–`[14]` no chat).  
**Evidência:**  
![Print do chat 3](evidencias/pergunta-3-citacao.png)

## Materiais Gerados pelo NotebookLM
- **Mapa mental:** [`evidencias/mapa-mental.png`](evidencias/mapa-mental-godot.png)
- **Slides de estudo:** [`evidencias/slides-estudo.pdf`](evidencias/slides-estudo-godot.pdf)
