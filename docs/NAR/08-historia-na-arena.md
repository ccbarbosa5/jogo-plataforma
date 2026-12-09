# NAR-08 — A história no formato de arena (NAR-6) · v1

Base: **D-077** (arena com visão de cima), D-079 (GD-09 aprovado), D-063 (limite de fala), D-064 (colchetes), D-072 (Oferta), D-075 (abertura v2), D-045 (segredos). Números do jogo: `docs/GD/09-arena-e-ondas.md`.
Status: **proposta padrão em uso** (não muda nenhuma decisão). A pergunta da abertura (seção 6) é do dono.

**Ideia:** a história continua a mesma, mas **quase nada interrompe a luta**. As conversas longas ficam na **nave**. Na arena, só falas rápidas no topo, e a caixa grande aparece em 4 momentos: chefe chega, chefe muda de fase (só na 1ª vez), chefe cai, Oferta.

## 1. Regras de texto na arena
1. **Caixa grande (pausa o jogo, D-032):** só na nave, na entrada e na derrota do chefe, na 1ª troca de fase do chefe, na tela de Oferta e no salto entre planetas. No máximo **4 falas** por vez; a exceção são as cenas que tocam **1 vez na vida** (máximo 13, no fim do VS).
2. **Fala rápida no topo (não pausa):** no máximo **2 por onda**, com pelo menos **5 s** entre elas; se a fila passar disso, a fala mais nova é descartada. Nunca toca nos 2 primeiros segundos da onda nem durante o aviso de um ataque do chefe.
3. **Loja do Ilo:** a fala do mercador aparece num **balão dentro da loja**, some sozinha em 4 s e **não pede clique**.
4. **Tela de nível:** sem falas.
5. Quase toda fala nova é **1ª vez** (flag permanente). Uma run normal, depois da primeira, tem **menos de 10 falas**, quase todas sem pausa.
6. Regras de sempre: até 120 caracteres (limite 160, D-063), colchetes nunca aparecem (D-064), sem spoiler da ECO (D-045).

## 2. Onde cada fala entra (run de Varrek)
| Momento | Falas | Tipo |
|---|---|---|
| Novo jogo | Abertura v2 (NAR-07) → ABER_01–18 na nave → HANG_01–09 | caixa grande (nave) |
| Descidas seguintes | HANG_R1–R6 (sortear 1) | caixa grande (nave) |
| Onda 1, início (1ª vez) | QUED_01 | topo |
| Onda 1, 1º inimigo morto (1ª vez) | QUED_04 | topo |
| Onda 2, início (1ª vez) | CAMI_01 | topo |
| Onda 2, 1º salto de Chacal (1ª vez) | QUED_02 | topo |
| Onda 3, 1º Ninho nasce (1ª vez) | **CAMI_00 (muda)** | topo |
| Fim da onda 3, enquanto a Sucata voa (1ª vez) | REG1_01–03 | topo |
| Fim da onda 4, enquanto a Sucata voa (1ª vez) | CAMI_02–04 (o sinal) | topo |
| Loja (cada visita) | LOJA_* (seção 4) | balão da loja |
| Onda 5 | Ur-Kesh (seção 3) | caixa grande + topo |
| Morte | UREK_M* (se foi ele) → nave: MORT_* (1ª vez) ou 1 fala de "mortes seguintes" | caixa grande |
| Nave entre runs | NAR-01 §12–15 e NAR-04 continuam iguais | caixa grande (nave) |

**Falas que mudam:**
| ID | Fala nova | Motivo |
|---|---|---|
| CAMI_00 | RYKER: "Um ninho Vesh no meio das naves mortas. O que eles guardam aí dentro?" | Não há mais a sala 3 com o cenário dos corpos. A pista continua. |
| QUED_02 | Igual. Gatilho novo: 1º Chacal avisando o salto. | O dash continua sendo a única ação (D-079). |
| QUED_03 | Igual. Gatilho novo: 1ª compra do Grilhão na loja (balão). | O Grilhão virou arma. |

**Saem:** CAMI das salas 5 e 7 como lugares (o texto continua, só o gatilho muda, como na tabela acima).

## 3. Ur-Kesh (onda 5) — 2 fases (GD-09 §9.2)
| Momento | Falas | Tipo |
|---|---|---|
| Entrada, 1º encontro | UREK_01–06 (1 vez na vida) | caixa grande |
| Entradas seguintes | UREK_BR/BR2, UREK_3, UREK_5, UREK_G1–G3b (mesma prioridade do NAR-01 §9.2) | caixa grande, 1–2 falas |
| Fase 1 (andador) | barks da fase 1 (NAR-01 §9.3), 1 a cada 15 s no máximo | topo |
| Troca para a fase 2 (≤ 50%), 1ª vez | UREK_F3a–F3e (1 vez na vida) | caixa grande |
| Troca para a fase 2, vezes seguintes | 1 par sorteado (NAR-01 §9.5) | topo |
| Fase 2: chama os 6 Chacais | **UREK_F2c (muda)**: UR-KESH: "Chacais! Cerquem o rato!" | topo |
| Fase 2: pouca vida | "Eu não... caio... para um RATO!" | topo |
| Derrota | seção 5 | caixa grande |

- **Saem:** UREK_F2a, F2b e F2d (a fase do andador danificado não existe mais) e o bark do **contra-ataque de gladiador** (não há essa ação).
- **Guardados** para quando houver Oferta antes do chefe (planetas 2 a 4): UREK_K, UREK_V, UREK_KV1–KV2. Na run de Varrek a Oferta só vem **depois** do Ur-Kesh.
- Os barks "Rugido do clã" e "Machado arremessado" só entram se o GD-09 v0.2 criar esses ataques.

## 4. Loja do Ilo (entre as ondas)
Balão na loja, sem clique. Usa as falas do NAR-01 §7 com estes ajustes:
| ID | Mudança |
|---|---|
| LOJA_01–03 | 1ª loja da vida. LOJA_03 termina em **"Sucata, por favor."** (era "Créditos"). |
| LOJA_R1–R3 | Entrada nas lojas seguintes, 1 a cada 2 lojas (sortear). |
| LOJA_C1 | Compra de arma ou item. |
| LOJA_C2 | Compra de item de cura (se houver). |
| LOJA_C4 | Rolar de novo (reroll). |
| LOJA_C5 | Clicou em algo sem Sucata suficiente. |
| LOJA_C6 | Juntou duas armas iguais (a arma sobe de nível). |
| **LOJA_T1 (nova)** | Travou uma oferta (cadeado). MERCADOR: "Guardado. Sem juros. Hoje." |
| LOJA_S1/S2 | Saída sem comprar / depois de comprar. |
| LOJA_P1 / P2 | Pistas: agora na **10ª** e na **25ª** loja da vida (são 4 lojas por run). |

## 5. Depois do chefe: Oferta, vitória e Sem Descanso
Ordem na 1ª vitória: **VITO_01–04 → Oferta → VITO_W1–W3 → VITO_05–10 → "Sem Descanso liberado"**.

**Tela de Oferta (GD-09 §8.3), 1ª vez na vida** (caixa grande antes das cartas):
| ID | Falante | Fala |
|---|---|---|
| KHAR_01 | TOR-AMA | Krat'zu. O rato que mordeu o campeão. *(igual: agora faz sentido, ele acabou de vencer Ur-Kesh)* |
| KHAR_02 | RYKER | Se veio me levar de volta pra arena, entra na fila. |
| **KHAR_03 (muda)** | TOR-AMA | O Clã Ossoferro não acorrenta quem derruba campeões. Ur-Kesh é clã pequeno. Você não. |
| VESH_01 | COLMEIA | Nós vemos um corpo sozinho. |
| VESH_02 | RYKER | Ótimo. Inseto falante. |
| VESH_05 | COLMEIA | Nós ainda não decidimos. Aceite isto. Multiplique-se. |

- Depois da escolha: Kharn → KHAR_05 e KHAR_06; Vesh → VESH_06 e VESH_07; a 3ª carta (aleatória) → sem fala.
- **Saem:** KHAR_04 (Ur-Kesh já caiu) e VESH_03–04 (texto demais nesta tela).
- **Ofertas seguintes:** 1 fala sorteada de cada facção, no balão da carta, sem clique. As pistas VESH_P1, P2/P2b continuam a partir da 3ª Oferta Vesh escolhida.
- **DUAL_01–02** ficam guardados: só acontecem quando a run tiver 2 chefes (planeta 2 em diante).

**Vitória:** VITO_01–10 continuam iguais (NAR-01 §9.6). O fim ganha um sentido novo: a ECO diz "Descanse" (VITO_09), o Ryker responde **"Sem descanso"** (VITO_10), e logo depois aparece: **SEM DESCANSO LIBERADO**. O VITO_W1–W3 explica por que o Bramido fica liberado (GD-09 §10).

**Modo Sem Descanso** (falas novas, todas no topo):
| ID | Gatilho | Falante | Fala |
|---|---|---|---|
| SEMD_01 | Início do modo, 1ª vez | ECO | Sem descanso, então. Eu conto as ondas. Você só precisa continuar vivo. |
| SEMD_02 | Início, vezes seguintes (sorteio) | ECO | De novo? Tudo bem. Eu adoro ver você teimar. · Varrek não cansa. Você também não. |
| SEMD_03 | A cada 10 ondas | ECO | Mais dez. Eu contei. |
| SEMD_04 | Passou o recorde | RYKER | Novo recorde. Alguém anota isso. |
| SEMD_05 | Logo depois do SEMD_04 | ECO | Já anotei. Eu anoto tudo sobre você. |

## 6. Abertura v2 — fica ou encurta? (pergunta ao dono)
**Proposta padrão (em uso): fica a v2 (~94 s)**, com 1 ajuste. Ela toca **só no 1º Novo jogo**, é pulável e as imagens do ART-8 já existem. Nada nela fala de pulo ou plataforma: o quadro 11 já mostra a horda e o "morrer = voltar", que é exatamente o formato novo.
- **Ajuste:** no fim do quadro 12, o jogo vai para a nave (ABER), o Hangar e depois a **onda 1 de Varrek** (era "a sala 0").
- **Opção B (se o dono quiser mais curto, ~57 s):** só os quadros 2, 3, 4, 8, 10, 11 e 12 (falas AB_03–07, AB_12, AB_14–18). Perde o mapa da galáxia, o Portão e a queda; o ABER_03 conta o Portão logo depois, na nave.
- Com isso, o **DEV 32 (abertura v2)** deixa de estar pausado.

## 7. Entre planetas e Códice
- **Salto entre planetas** (GD-09 §2; só quando houver Tarvo): caixa grande curta, 2 falas, depois da última loja do planeta.
  - SALT_01 · ECO: "Segure firme. Saltar dói um pouco. Em mim, não em você."
  - SALT_02 · RYKER: "Que reconfortante."
  - Falas próprias de cada planeta ficam para o NAR-09 da Fase 3 (pendência do NAR).
- **Desbloqueios ligados ao Códice (GD-09 §10):** cada desbloqueio abre ou completa uma entrada do Códice (NAR-05 §5), com o mesmo gatilho:
| Conquista | Libera | Entrada do Códice |
|---|---|---|
| Vencer Ur-Kesh | Bramido | Ur-Kesh (parágrafo extra) e Bramido |
| Conhecer Vossa Margem na nave | Liquidação | Vossa Margem e Liquidação |
| 1ª Oferta Kharn / Vesh | (nada) | Tor-Ama / A Colmeia |
| Chegar à onda 20 do Sem Descanso | (sugestão ao GD) | Varrek (parágrafo extra) |

## 8. Para o DEV
- Nada muda agora em `data/dialogos/vs_varrek.json`: o jogo antigo ainda usa esse arquivo. As falas da arena entram junto com a tarefa que cria o momento: Ur-Kesh, Oferta e Sem Descanso no **DEV 37**; loja e falas das ondas quando o DEV ligar os diálogos na arena.
- IDs novos: LOJA_T1, SEMD_01–05, SALT_01–02. IDs que mudam: CAMI_00, KHAR_03, LOJA_03, UREK_F2c. Os gatilhos novos estão nas seções 2 a 5.
