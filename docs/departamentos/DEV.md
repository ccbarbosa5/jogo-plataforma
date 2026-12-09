# DEV — Programação · Status

Última atualização: 2026-11-27 (DEV 36). Formato curto (D-048).

## Status
- **Item 36 ✔: as 8 armas e o bônus de família (GD-09 §5).** Novas: Bramido (5 balins, empurrão 1× por disparo), Granada de Clã (arco + explosão em área), Ferrão (Ácido: acúmulos que ferem com o tempo), Ninhada (larvas que perseguem), Liquidação (ricocheteia 2×, Lucro +1 Sucata), Lanterna da Vigília (2 esferas em órbita, 2 toques/s). Bônus de família 2/3/4+ por armas diferentes (`AtributosArena.bonus_de_familias`), mostrado na loja. Números em `data/arena/arena.json` (FER-2). 385 testes.
  - **Fica para depois:** desbloqueio das armas (campo `desbloqueio` já no JSON; hoje todas aparecem na loja), Abalo da Granada, arte própria dos projéteis.
- **Item 35 ✔: nível, atributos e loja completa (GD-09 §6–8).** Sucata = dinheiro + XP; nível (n+3)², +1 de vida por nível; no fim da onda, tela de nível (4 atributos, raridade C/R/E/L, troca 2/+2). `AtributosArena`: dano (fixo + %), crítico, cadência, alcance, armadura (até ×0,40), esquiva (até 60%), velocidade, regeneração, roubo de vida, coleta, sorte. Loja: armas e 8 itens de atributo (`data/arena/arena.json`), cadeado e preço de item por onda. HUD mostra o nível. 377 testes.
  - **Fica para depois:** itens com efeito especial (Couro de Arena, Grito de Guerra...), Gambiarras como itens, vender arma.
- **Item 34 ✔: arena com arte (ART-02, pacote 11).** Chão de Varrek (11A) no fundo; 4 destroços sólidos sorteados (`ObstaculosArena`, longe do centro e uns dos outros; o Zangão voa por cima); Ryker com pernas + tronco + dash de sempre, Roedor e Zangão com as folhas do ART-4, todos com sombra, `flip_h` e `y_sort`; marca de nascimento na cor AVISO; Sucata 8×8. Parede de 24 px. 372 testes.
- Correção (PR #60): S e seta para baixo na arena (ações `mover_cima`/`mover_baixo`, sem depender do "Agachar").
- **Item 33 ✔: protótipo da arena (D-077/D-078, GD-09).**
  - **Onde:** `scenes/arena/arena.tscn`, `scripts/arena/` (10 arquivos), números em `data/arena/arena.json`. Não usa nada do código de plataforma. Menu inicial: botão **"Arena (teste)"**.
  - **Tem:** Ryker de cima (8 direções, dash, vida 10, invencível 0,5 s); Mordida e Grilhão automáticos, 6 slots e fusão I→IV; Roedor e Zangão (zigue-zague) com força por onda; 3 ondas (30/40/50 s, pico na 3ª) com marca de 1,0 s, ≥ 6 tiles do Ryker, teto 40; Sucata com ímã e puxada no fim da onda; loja do Ilo (4 ofertas, preço por onda, reroll 1 + onda); pausa com Esc; tela de vitória ou morte.
  - **Arte provisória:** círculos e losangos desenhados no código, até o ART-9.
  - **Falta (DEV 34+):** nível e atributos, itens, travar oferta, outras armas, inimigos e chefe, mira manual, obstáculos, Núcleos.
  - 13 testes novos (369 no total).
- Publicado no itch: até o DEV 35 (o DEV 36 ainda não).
- **Jogo antigo** (itens 8–32, pedidos e pendências da plataforma): `docs/arquivo/DEV-jogo-antigo.md`.

## Pendências (arena)
- Desbloqueio das armas (campo `desbloqueio` no `arena.json`); Abalo da Granada; itens especiais e Gambiarras; Núcleos.
- **Versões com nome** (ex.: v0.2.0): esta sessão não cria tags no GitHub. O dono cria a tag em GitHub → Releases, e o workflow publica com esse nome.

## Perguntas
- [PARA: DIR] PERGUNTA: o Códice ficou dentro do terminal "Arquivo da Ponte", sem um ponto próprio na nave. **Proposta padrão:** manter assim até a ART desenhar um objeto para ele (um livro ou painel); aí vira um ponto próprio.
