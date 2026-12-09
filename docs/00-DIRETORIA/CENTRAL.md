# CENTRAL — No Rest (versão curta, modo econômico)

> **Migração para o Claude Code (2026-11-24, D-076).** Os documentos do estúdio saíram do Projeto "No Rest" do claude.ai e agora moram **neste repositório, na pasta `docs/`**. O caminho de cada doc é o mesmo de antes, com `docs/` na frente (ex.: `docs/GD/09-arena-e-ondas.md`). **A versão do repositório é a oficial**; o Projeto do claude.ai fica só como arquivo antigo.

## 1. Regras (todas as sessões)
0. **AVISE ANTES DE FAZER (D-059):** toda vez que receber uma mensagem do dono, **a primeira coisa da resposta** é dizer em 2 a 4 linhas, em português simples, **o que vai fazer** (qual tarefa, o que vai criar ou mudar, o que vai entregar). **Não espere confirmação:** avise e comece logo em seguida.
1. **Papéis (D-076):** no Claude Code, uma sessão pode fazer o trabalho de qualquer departamento (DIR, GD, NAR, ART, DEV). Quando o dono disser "como Arte", "como Game Design" etc., siga as regras daquele departamento e atualize o doc dele. Os agentes de cada departamento estão em `.claude/agents/`. Dúvida que só o dono pode decidir: pergunte direto a ele, com uma proposta padrão.
2. **Modo econômico (D-048, D-080; regras no `CLAUDE.md`):** uma sessão por tarefa; não vigiar PR; faça **só a tarefa da mensagem do dono**. Leia só o que ela pedir. Para decisões, veja a seção 3 abaixo (decisões novas) e **procure** em `docs/00-DIRETORIA/DECISOES.md` pelo número ou assunto (`grep`); não leia o arquivo inteiro.
3. Nunca contradiga uma decisão oficial; para mudá-la, peça ao dono e registre a decisão nova aqui e em `DECISOES.md`.
4. Código e docs: branch `<depto>/<descricao>` a partir da `main` mais recente, PR com testes passando. Ninguém faz commit direto na `main`. **Não empilhe um PR em cima de outro ainda aberto.** Mudanças em `docs/` também vão por PR.
5. Ao terminar, atualize o `docs/departamentos/<CÓDIGO>.md` do departamento **de forma curta** e marque ✔ na tarefa na seção 5.
6. Antes de salvar, confira a seção 2 (Últimas mudanças).
7. **AUTO-MERGE (D-050, D-080):** o workflow `Testes` integra o PR sozinho (squash) quando os testes passam e não há conflito (job `integrar`). PR que muda decisão oficial e espera o dono: abrir como **rascunho**. Ninguém precisa vigiar o PR.
8. **Erro que não consegue resolver, ou decisão a mudar:** pare e explique ao dono (o que tentou, o que falhou, o que decidir).
9. **"continue"** = pegue o próximo item não marcado da lista na seção 5.
10. **Repositório (D-051):** `<REPO>` = `ccbarbosa5/no-rest` (o nome antigo `ccbarbosa5/jogo-plataforma` redireciona). itch.io: `ccbarbosa/no-rest`, Secret `BUTLER_API_KEY`. **Nunca** colar chaves em conversa, doc ou commit.

## 2. Últimas mudanças (as 5 mais novas)
- 2026-12-09 — **NAR-6 ✔**: `docs/NAR/08-historia-na-arena.md`. Conversas longas só na nave; na arena, falas rápidas no topo (máx. 2 por onda) e caixa grande só no chefe, na Oferta e no salto. Falas ajustadas (Ur-Kesh em 2 fases, Oferta depois do chefe, loja com Sucata) e novas (modo Sem Descanso). Abertura v2 fica (pergunta ao dono na §6); DEV 32 sai da pausa. — NAR, DEV
- 2026-12-09 — **D-080 (dono): economia de tokens.** PR integra sozinho quando os testes passam; testes por pasta (11 s em vez de ~4 min); GD-01 a GD-08 foram para `docs/arquivo/`; regras no `CLAUDE.md`. — TODOS
- 2026-11-27 — **DEV 36 ✔**: as 8 armas na arena (Bramido, Granada, Ferrão com Ácido, Ninhada, Liquidação com ricochete, Lanterna em órbita) e bônus de família. 385 testes. Próximo: DEV 37 (ondas 4–5 e Ur-Kesh). — DEV, GD
- 2026-11-25 — **DIR: 5 tarefas novas FER-1 a FER-5** (seção 5), ideias aproveitadas do template Claude-Code-Game-Studios: bloquear comandos perigosos, teste contra números soltos no código, lista de corte do VS, checagem de balanceamento e modelo de relatório de teste de jogo. O resto do template (49 agentes, sprints, ADRs) não serve: pesado demais para o modo econômico. — DIR, DEV, GD
- 2026-11-25 — **DEV 35 ✔**: nível e experiência (a Sucata conta), tela de nível com 4 atributos, 14 atributos valendo nas armas e no Ryker, loja com itens e cadeado. 377 testes. Próximo: DEV 36 (6 armas + famílias). — DEV, GD

## 3. Decisões novas (também copiadas no fim de DECISOES.md)
- **D-080 — Economia de tokens.** *(dono, 2026-12-09)* Uma sessão por tarefa; o workflow `Testes` integra o PR sozinho (job `integrar`; rascunho não integra) e ninguém vigia PR; testes locais por pasta (`PASTA_TESTES`); docs do jogo antigo em `docs/arquivo/` (não ler por padrão); sem subagentes, Graphify ou imagens sem pedido do dono; respostas curtas. Regras no `CLAUDE.md`.
- **D-079 — GD-09 aprovado como está.** *(dono, 2026-11-24)* Sim para as 5 perguntas do GD-09 §12: 4 planetas × 5 ondas (VS: Varrek + modo Sem Descanso); recurso único **Sucata**; **dash** é a única ação, Granada e Grilhão viram armas; **vida 10**; Gambiarras viram itens de arma e Ofertas viram a escolha grátis depois de cada chefe.
- **D-078 — Código do jogo novo separado.** *(dono, 2026-11-24)* O jogo de arena nasce em pastas próprias: `scenes/arena/`, `scripts/arena/`, `data/arena/`, `tests/arena/`. O código novo **nunca usa** código de plataforma (jogador, salas, run, portas, gravidade). Peças boas (menus, diálogo, nave, Códice, save, fontes, números de dano, testes) são **reaproveitadas** como estão; armas, itens, ondas e inimigos são **reescritos** mais simples na arena. Quando a arena estiver pronta, **um PR apaga todo o código antigo** de uma vez (nada comentado ou abandonado).
- **D-077 — Mudança total: arena com visão de cima (formato do Brotato).** *(dono, 2026-11-24)* Escolhida a opção **A** (total), não o híbrido.
  - **Jogo:** visão de cima, arena fechada; **ondas curtas** com chefe no fim; **até 6 armas** que atiram sozinhas (mira manual como opção); inimigos soltam material (dinheiro + experiência); **loja entre as ondas**; ao subir de nível, escolher 1 entre alguns atributos. Números: GD-09.
  - **Fica:** história, mundo e personagens (Ryker, Eco/ECO, Vasha, Kharn, Vesh, Ilo, Vigílios, planetas). Cada planeta vira uma arena. Segredos da D-045 continuam.
  - **Progressão permanente: versão pequena** (substitui as árvores da D-058; GD-09 define).
  - **Perdem o efeito:** D-062 (horda da esquerda para a direita), D-069, D-070, D-071, D-074 e as partes de pulo/plataforma da D-052. Revisar com o dono: D-058 (Gambiarras/Ofertas podem virar itens da loja), D-061, D-075 (abertura).
  - **Regras:** seguimos o **gênero**, sem copiar nome, personagens, arte ou visual do Brotato. A `main` continua jogável: o modo novo nasce ao lado do atual e só o substitui quando estiver pronto.
- **D-076 — Claude Code.** *(dono, 2026-11-24)* O estúdio passa a trabalhar no Claude Code. Docs em `docs/` (versão oficial), regras no `CLAUDE.md` da raiz, agentes por departamento em `.claude/agents/`. O Projeto "No Rest" do claude.ai vira arquivo; não editar mais lá.
- **D-075 — Abertura v2** (roteiro `docs/NAR/07-abertura.md` v2): vale (NAR-6, proposta padrão; NAR-08 §6).
- **Decisões D-074 e anteriores:** em `DECISOES.md` (procure com `grep -n "D-0xx"`). Valem as que a D-077 não tirou.

## 4. O jogo em 10 linhas
- **No Rest:** arena com visão de cima no gênero do Brotato (D-077): ondas curtas, Sucata (dinheiro + XP), loja do Ilo entre ondas, até 6 armas automáticas, níveis com atributos. Pixel art 480×270, Godot 4.5.1. Números: `docs/GD/09-arena-e-ondas.md` e `data/arena/arena.json`. Código: `scripts/arena/` (D-078).
- **Ryker Vale**, gladiador fugitivo; dash; 8 armas em 5 famílias (Arena, Kharn, Vesh, Ilo, Vigília).
- Run: 4 planetas × 5 ondas (chefe na 5ª): **Varrek** (Ur-Kesh) → Tarvo → Zhinn → **Vigília**. VS: só Varrek + modo Sem Descanso.
- Nave **Eco**; a **ECO** é a máscara secreta da Rainha **Vasha** (final verdadeiro). ⚠ Segredo.
- Facções: **Kharn**, **Vesh**; mágica: **Vigílios**; mercador: **Ilo**. Depois de cada chefe, uma **Oferta** de facção.
- Pilares: **caos controlado** · **toda run conta** · **pequeno no meio de gigantes**.
- Repositório: https://github.com/ccbarbosa5/no-rest · itch.io: https://ccbarbosa.itch.io/no-rest (rascunho; botão "Arena (teste)")

## 5. Listas de trabalho (uma tarefa por vez, em ordem; marque ✔ ao integrar)
**Concluídos:** jogo antigo (DEV 8–31, GD-1–3, ART-1–8, NAR-1–5) · arena: GD-9, ART-9, DEV 33–36 ✔ (PRs #57–#65, 385 testes).

**Nova direção (D-077), nesta ordem:**
- ✔ NAR-6. **Ajustar a história ao formato** (pouco texto, `docs/NAR/08-historia-na-arena.md`): onde entram falas (nave, entre ondas, chefes); abertura v2 vale ou encurta?
- DEV 37. **Ondas 4–5 de Varrek**: Chacal, Cuspidor, Guerreiro, Artilheiro, Muralha, Ninho, Brutamontes e o chefe **Ur-Kesh**; Ofertas depois do chefe; modo Sem Descanso (GD-09 §2, §8.3, §9).
- DEV 38+. Itens especiais, Gambiarras, progressão pequena (Núcleos). Último: trocar o modo e **apagar o código antigo** (D-078).

**Ferramentas do estúdio (ideias do template Claude-Code-Game-Studios, nesta ordem; podem ser feitas entre as tarefas acima):**
- FER-1 (DEV). **Bloquear comandos perigosos:** `.claude/settings.json` com lista de proibidos (`rm -rf`, `git push --force`, `git reset --hard`, `git clean -f`).
- FER-2 (DEV). **Teste contra números soltos no código:** teste em `tests/` que falha se `scripts/arena/` tiver dano, vida, velocidade ou preço escrito direto na lógica (fora de `@export` ou `data/arena/arena.json`). Com lista de exceções simples (0, 1, cores, tempos de animação).
- FER-3 (GD/DIR). **Lista de corte do Vertical Slice:** o que entra e o que fica fora do VS da arena (Varrek + Sem Descanso), com o motivo de cada corte; o dono escolhe cada um.
- FER-4 (GD). **Checagem de balanceamento:** analisar `data/arena/arena.json` (dano por segundo de cada arma, preços da loja × Sucata por onda, curva de nível) e apontar valores fora da curva e combinações quebradas. Relatório em `docs/GD/`.
- FER-5 (GD). **Modelo de relatório de teste de jogo:** modelo curto em `docs/GD/` para o dono anotar o que sentiu jogando; cada ponto vira tarefa aqui.

**Liberado pelo NAR-6:** DEV 32 (abertura v2, com o ajuste do NAR-08 §6; entra na fila quando o dono quiser). **Pausado pela D-077:** GD-4 (pulo e enxame, perde o sentido).

**Perguntas abertas nos docs dos departamentos** (responder com o dono quando ele quiser): DEV — Códice como ponto próprio na nave; ART — **arena com personagens de lado sobre chão visto de cima (padrão em uso)**, símbolo Vesh roxo/verde no mapa, Mordida laranja e preta, apagar a fonte Atkinson.

**Pausados:** AUD (som do logo e música da abertura), QA e MKT ainda não abertos.
