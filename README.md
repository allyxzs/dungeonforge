# 🏰 DungeonForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/dungeonforge/actions/workflows/ci.yml/badge.svg)

**Gerador e editor de masmorras para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É o lugar onde a aventura acontece na família Forge — o MapForge desenha o mundo, o TileForge os mapas em tiles, o BossForge os inimigos, e o DungeonForge gera a **masmorra inteira**: salas, corredores, portas, armadilhas, baús e o chefe esperando no fim.

![Demo](assets/demo.gif)

## ✨ O que ele faz

- **Geração procedural com seed** — salas retangulares ligadas por corredores em L, com parâmetros de largura/altura da grade (32–80 × 22–56), número de salas (4–20), tamanho mín./máx. das salas e corredores extras (laços/atalhos), mais presets de tamanho **Pequena/Média/Grande/Enorme**. **Mesma seed + mesmos parâmetros = mesma masmorra, sempre** — dá para compartilhar fases só mandando o número (tem botão **📋 Copiar seed**). A geração **garante conectividade total**: todo o chão é alcançável a partir da entrada (reparo automático por BFS se algo ficar isolado).
- **Povoamento automático** — entrada 🏁 na primeira sala, saída 🌀 e chefe 👹 na última, baús 🧰, inimigos 👾 e armadilhas ⚠️ espalhados longe da entrada, portas 🚪 nos estrangulamentos naturais dos corredores e tochas 🔥 nas paredes encostadas no chão.
- **4 temas visuais** — 🪦 Cripta, 🪨 Caverna, 🏛️ Templo e 🧊 Gelo, trocáveis a qualquer momento sem mudar o mapa.
- **Editor manual com 11 ferramentas** — chão, parede, porta, armadilha, baú, inimigo, chefe, entrada, saída, tocha e apagar; clique ou arraste no mapa (funciona no celular). Entrada e saída são únicas: colocar de novo move a anterior, e não dá para murar nenhuma das duas.
- **Estatísticas ao vivo** — salas geradas, células de chão, portas, armadilhas, baús, inimigos + chefe, **passos até a saída** (BFS), **% explorável** e **conectividade**; se a saída ficar inalcançável após uma edição manual, ele avisa "sem caminho!". Tem **zoom** do mapa e **minimapa** com entrada/saída/baús destacados.
- **🗡️ Testar jogando** — um herói 🧙 entra pela entrada com 10 HP e você anda com setas, WASD ou os botões na tela: armadilha −2 HP, inimigo −1 HP, chefe −3 HP, baú +10 de ouro. Chegue à saída sem zerar o HP!
- **Biblioteca + autosave** — várias masmorras salvas no `localStorage`, exemplo genérico **“Masmorra de Aurel”** (seed 42, 9 salas, saída a 33 passos — não é cânone de Lia Adventure), criar/duplicar/excluir e exportar/importar **JSON** próprio com validação (`{app:"dungeonforge", version, name, theme, seed, w, h, rooms, gen, grid, markers}` — e também aceita conjunto `{app:"dungeonforge", version, name, dungeons:[...]}` por grade ou seed+parâmetros; JSON de outro app, quebrado ou com grade inválida é recusado sem travar). Também exporta **ASCII** (`#` parede, `.` chão, `<` entrada, `>` saída, `C` chefe, `$` baú, `^` armadilha, `+` porta, `*` tocha) e **PNG** do mapa. Mascote Lia no cabeçalho, no mesmo mapa 16×16 dos outros Forges. Responsivo, sem rolagem horizontal no celular.

![Editor](assets/print-editor.png)
![Tema Gelo](assets/print-tema.png)
![Testando jogando](assets/print-teste.png)

## ▶️ Como usar

Abra o `index.html` no navegador ou use a versão publicada: **https://allyxzs.github.io/dungeonforge/**. Não precisa instalar nada. Gere com uma seed, ajuste à mão o que quiser, entre para testar jogando e exporte o JSON para guardar ou usar no seu jogo.

## ⚠️ Limites honestos

- O JSON é o formato **próprio do DungeonForge** — não é formato de Godot, Unity ou RPG Maker. A grade vai como linhas de `#` (parede) e `.` (chão), com os marcadores em coordenadas.
- Os dados vivem só no `localStorage` **daquele navegador**; limpar os dados do navegador apaga as masmorras (exporte o JSON para guardar).
- As salas são retângulos ligados por corredores em L numa grade 2D (até 80×56 pelos controles) — sem salas redondas, rios, pontes ou vários andares. O JSON guarda a grade editada; o formato de conjunto por seed recria a masmorra gerada, mas **não** preserva edições manuais.
- O teste jogável é uma **simulação simples**: sem combate por turnos (inimigo/chefe só cobram HP ao pisar), sem inventário, sem névoa de guerra e um herói só.
- Portas são marcadores visuais — no teste elas não trancam nem pedem chave.
- O exemplo “Masmorra de Aurel” é genérico, **não é cânone** de Lia Adventure.

## 🛠️ Família Forge

PixelForge (sprites) · PaletteForge (paletas) · TileForge (mapas em tiles) · CharForge (personagens) · AnimForge (animação) · SfxForge/BeatForge (som) · StoryForge (diálogos) · QuestForge (missões) · ItemForge (itens) · MapForge (mundo) · BossForge (inimigos e chefes) · SkillForge (habilidades) · ParticleForge (partículas) · **DungeonForge (masmorras)**

Feito com 💙 no Brasil 🇧🇷
