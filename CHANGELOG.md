# Changelog — DungeonForge

## Não lançado

### Acessibilidade

- O canvas do mapa (`#board`) ganhou `role="img"` e `aria-label` descrevendo a
  masmorra desenhada; antes não tinha nome acessível.

## 1.0.0

Versão atual descrita no README: gerador e editor de masmorras para jogos em
pt-BR, em arquivo único (`index.html`), sem dependências.

### Adicionado

- Geração procedural com seed: salas retangulares ligadas por corredores em L,
  parâmetros de grade (32–80 × 22–56), número de salas (4–20), tamanho das
  salas e corredores extras, presets Pequena/Média/Grande/Enorme e botão de
  copiar a seed. Mesma seed e parâmetros geram a mesma masmorra, com
  conectividade total garantida (reparo automático por BFS).
- Povoamento automático: entrada, saída, chefe, baús, inimigos, armadilhas,
  portas nos estrangulamentos e tochas nas paredes.
- 4 temas visuais (Cripta, Caverna, Templo e Gelo), trocáveis sem mudar o mapa.
- Editor manual com 11 ferramentas, por clique ou arraste, também no celular;
  entrada e saída são únicas e não podem ser muradas.
- Estatísticas ao vivo (salas, chão, portas, armadilhas, baús, inimigos +
  chefe, passos até a saída por BFS, % explorável e conectividade), com aviso
  de "sem caminho!", zoom do mapa e minimapa.
- "Testar jogando": herói com 10 HP andando por setas, WASD ou botões na tela,
  perdendo HP em armadilha, inimigo e chefe e ganhando ouro em baú.
- Biblioteca com autosave no navegador, export/import em JSON próprio validado
  e exportação em ASCII e PNG; exemplo genérico "Masmorra de Aurel"
  (seed 42, 9 salas).
