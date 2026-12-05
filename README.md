# MALHA FINA

Arena shooter de sobrevivência em primeira pessoa. 17h57: você é o sistema que calcula os impostos da firma, e o governo mudou a regra de novo, sem explicar como calcula. Notas fiscais correm até você, o fiscal aplica multas, o Diário Oficial publica mais notas, e **decretos mudam as regras do jogo no meio da partida**. A pontuação é o tempo de serviço; passar das 18:00 (fim do expediente) é a meta.

Cenário: **miniatura numa mesa de escritório**. A arena é uma planilha impressa (folha A4) em cima de uma pilha de processos; em volta, objetos gigantes (caneca, monitor com o Excel travado, teclado, calculadora, grampeador, canetas, carimbo, post-its) e a janela no pôr do sol das 18h. Cair da folha é despencar da pilha.

Identidade: **o jogo muda as regras e você se adapta** (o malabarismo de quem cuida de sistema fiscal no Brasil), em cima de **quem voa ganha** (pulo emendado, pisão, abate no ar rende o dobro, rebater multa com o concentrado). Referências: Devil Daggers (arena, tempo como placar) e Megabonk (movimento como estrela, errar custa mas não encerra).

A versão anterior (ENXAME: botnet, synthwave, servidor do IR) foi guardada em `D:\Projetos\Enxame-Botnet\` para outro jogo.

Jam de fim de semana: 20 a 22/11/2026. Domingo à noite acabou.

## Rodar

Abra o `index.html` no navegador (dois cliques). Precisa de internet: o Three.js 0.160 (e `three/addons`) vem do unpkg por import map.

Se o navegador reclamar de algo ao abrir por `file://`, sirva a pasta:

    npx serve .

## Controles

| Tecla | Ação |
|---|---|
| WASD | mover |
| Espaço | pular (segurar emenda os pulos e mantém a velocidade) |
| Mouse segurado | rajada |
| Clique rápido | tiro concentrado (gasta 6; devolve multa) |
| R | recomeçar na hora |
| V | efeitos reduzidos (menos tremida e clarão), fica salvo |
| 1, 2, 3 | escolher o patch quando aparece "PATCH DISPONÍVEL" (o jogo pausa) |
| Esc | solta o mouse e pausa ("em pausa para o café") |

## Regras de design (não quebrar)

1. Dá para explicar o jogo em uma frase.
2. Errar custa caro (3 de vida, cair da arena mata). Recomeço instantâneo, sem tela no meio.
3. Uma arena, uma arma. Profundidade vem de movimento, prioridade de alvo e adaptação às regras, não de conteúdo.
4. Ondas e decretos vêm sempre na mesma ordem (semente fixa em `CFG.seed`, listas fixas), para dar para aprender e otimizar.
5. Sem menu e sem poder permanente. De uma partida para outra passam só o recorde, o **cargo** (carreira) e as **metas**; dentro da partida, os **patches** montam uma build.
6. Munição vem do abate: matar e se mexer para buscar é o que mantém você atirando.
7. O governo do jogo é opaco, o jogo não: todo decreto é anunciado com contagem e texto claro. Morte tem que ser entendível.

## Onde mexer

Tudo fica no `index.html`. O bloco `CFG` no topo do script concentra o "feel":

| Parâmetro | Efeito |
|---|---|
| `airCap` | quanto se ganha de velocidade por curva no ar (strafe). É o número mais importante |
| `friction`, `stopSpeed` | quão rápido para no chão |
| `accel`, `maxSpeed` | corrida no chão |
| `jumpSpeed`, `gravity` | altura e duração do pulo |
| `tapTime` | fronteira entre tiro concentrado e rajada |
| `streamSpread`, `burstSpread`, `burstCooldown` | precisão da rajada e do concentrado |
| `streamRate`, `burstPellets` | cadência da rajada e grampos do concentrado (base, antes dos patches) |
| `patchFirst`, `patchStep`, `patchSeed`, `patchChoices`, `xpPerOrb` | patches: quantos créditos custa cada um, semente das ofertas, quantas opções |
| `upgrades`, `up*` | a lista de patches (nome, descrição, nível máximo) e o efeito de cada nível |
| `careerRanks` | cargos da carreira e o recorde de tempo de cada um |
| `goals` | metas salvas (texto, o que mede, quanto precisa) |
| `reflect*` | devolver multa com o concentrado: folga, velocidade, dano, bônus de orbes |
| `stomp*`, `airKillOrbMult` | pisão e bônus de abate no ar |
| `decreeFirst`, `decreeEvery`, `decreeWarn`, `decrees` | **decretos**: quando entram, aviso, e a lista (texto, duração, regras que mudam, obrigação com prazo) |
| `powerup*`, `liminarTime`, `lag*` | power-ups: horário, lugares, duração e efeito |
| `enemyBaseSpeed`, `enemySpeedGain`, `enemyMaxSpeed` | pressão das notas ao longo do tempo |
| `waves` | **tabela de ondas**: em que segundo vem cada onda, quantos de cada inimigo, de quantas direções, nome e legenda |
| `waveLoopFrom`, `waveLoopGrowth`, `waveLoopTimeScale`, `waveLoopGap`, `spawnMin` | depois da tabela: repete mais cheia e mais rápida ("hora extra nº N") até a partida acabar |
| `minister`, `president`, `bossInset` | **chefes**: traços (`look`), vida, tamanho, distância, cadência, leque de multas, medida provisória, texto ao cair |
| `generator*` | Diário Oficial: vida, distância do centro, ritmo e tamanho das publicações |
| `shooter*`, `enemyShot*`, `shooterMaxCharging` | fiscal: vida, distância que mantém, cadência, aviso antes da multa, velocidade da multa, quantos carregam ao mesmo tempo |
| `maxHp`, `hurtInvuln`, `hurtKnock`, `hurtLift` | vida, invulnerabilidade e empurrão ao levar dano |
| `ammoStart`, `ammoMax`, `ammoRegen`, `burstAmmoCost`, `streamAmmoCost` | créditos (munição); o regen é só uma rede de segurança |
| `ammoPerOrb`, `healthEveryKills`, `orb*`, `pickupCombo*` | orbes: valor, certidão negativa a cada N abates, ímã, duração, tom subindo na coleta em sequência |
| `clockStart`, `clockDeadline` | relógio da história (17:57 até 18:00) |
| `enemyNames`, `tag*` | nomes que a mira mostra |
| `arenaHalfW`, `arenaHalfD` | tamanho da folha (arena retangular, 46 x 64 m) |
| `stackHeight`, `fallDeathY` | altura da pilha de processos e onde a queda mata |
| `sheet*`, `paperColor` | a planilha impressa do chão (colunas, linhas, valores, erros, título) |
| `wallColor`, `fog*`, `deskColor`, `monitor*` | sala, névoa, mesa, posição do monitor |
| `key*`, `window*`, `hemi*`, `shadowMapSize`, `exposure` | luz da luminária (com sombras), pôr do sol pela janela, ambiente, exposição |
| `paper*`, `fiscal*`, `dof*`, cores dos inimigos | tamanho e cor dos papéis |
| `music*`, `bpm` | musiquinha de espera procedural e quando cada camada entra |
| `dmgIndicatorTime`, `warn*`, `noticeTime`, `reduced*`, `airPopTime`, `fastMargin` | indicadores, avisos, efeitos reduzidos |
| `particle*`, `shake*`, `deathFlash*`, `hitMarkTime`, `glitchTime` | partículas, tremida, clarão, marca na mira |
| `volume`, `sfx`, `sfxRefDist`, `sfxRolloff` | som: volume, cada som sintetizado, alcance dos sons posicionais |
| `fovBase`, `fovSpeedGain` | campo de visão e o quanto abre com a velocidade |

Progressão: `upgrade` (oferta e escolha de patches), `UP` (níveis da partida), `weapon()` (arma com os patches), `gainXp`, `rankIdx`/`careerText` (carreira), `checkGoals`/`stats` (metas, salvas em `localStorage['malhafina.metas']`).

Funções principais: `movePlayer` (movimento), `fire` (tiro), `spawnWave` e `spawnEnemy` (ondas, tabela `ENEMY`), `updateShooter` e `updateGenerator`, `hurtPlayer` e `damageEnemy` (dano), `reflectShot` (devolver multa), `update` (colisões), `die` e `reset` (fluxo). Regras em vigor em `R` (os decretos mexem nelas, o código lê `R`), decretos em `decree`, power-ups em `power`, orbes em `orbs`, indicadores em `hud`, efeitos em `fx`, som e trilha em `sfx`, versão do sistema em `gainXp`/`loseLevel`.

## Estado atual

Elenco:
- **notas fiscais** (DANFE: papel com cabeçalho laranja, código de barras e contorno escuro): correm até você girando
- **fiscal** (bonequinho de terno azul-marinho, gravata, crachá, óculos, bigode e prancheta): mantém ~15 m, circula, sempre de frente para você, cresce antes de aplicar uma **multa** (bola de papel vermelho amassado, cor exclusiva); a multa pode ser devolvida com o concentrado
- **Diário Oficial** (pilha torta de papel com a capa "NOVA REGRA" em pé, sempre de frente): parado, publica 2 notas a cada 3 s até ser derrubado; prioridade de alvo
- **Ministro da Fazenda** (sub-chefe, 52 s, onda PACOTE FISCAL): alto e magro, cabelo escuro com entradas e têmporas grisalhas, terno e gravata azuis, pacote fiscal na mão; 24 hp, leque de 3 multas
- **Presidente** (chefe, 100 s, onda CADEIA NACIONAL): baixo e largo, barba branca cheia, careca com coroa grisalha, sobrancelha grossa, sorriso, gravata vermelha e faixa verde e amarela; 60 hp, leque de 5 multas e a cada 5 s assina uma medida provisória (3 notas em volta dele). Chefes têm barra de vida no topo, não estouram ao encostar, pisão tira 5, um de cada vivo por vez e não multiplicam na hora extra. Caricaturas por traços (`look` no `CFG`), sem citar nome
- **créditos** (moeda dourada): munição, e atualizam o sistema (v1–v4); **certidão negativa** (documento azul com check): recupera 1 vida a cada 25 abates

Feito:
- movimento estilo Quake (atrito, strafe aéreo, pulos emendados); arena retangular (folha A4), cair da borda mata
- rajada e tiro concentrado; tiro herda a velocidade do jogador; rajada gasta ½ por tiro, concentrado 6
- 3 de vida com empurrão e 1 s de invulnerabilidade; indicador de direção do dano; seta vermelha para multa fora da vista
- tabela fixa de 20 ondas (~95 s) com nome e legenda ("REFORMA TRIBUTÁRIA · IBS + CBS + tudo o que já existia", "NOVA PORTARIA · revoga a anterior, exceto no que não revoga"); depois, "hora extra nº N" mais cheia e mais rápida
- **decretos** a cada 30 s a partir de 25 s, anunciados com 5 s de antecedência no quadro do canto: alíquota da rajada dobra; incentivo só para abate em solo; obrigação acessória (entregue 12 créditos em 15 s ou leve multa = perde 1 vida); créditos valem metade; rajada suspensa e concentrado isento; gravidade reduzida; notas 30% mais rápidas
- **devolver multa**, **pisão**, **abate no ar (ou no chão, se o decreto mandar) rende o dobro**
- **patches** (no lugar do sistema v1–v4): créditos liberam "PATCH DISPONÍVEL", o jogo pausa e você escolhe 1 de 3 com 1/2/3. Doze opções: cadência, rajada dupla, concentrado largo, ímã, pisão em área, multa explosiva, pulo duplo, certidão extra (+1 vida), crédito presumido, lobby (decretos mais curtos), café (velocidade), advogado (invulnerabilidade). Ofertas fixas pela semente; dano não tira patch; a build aparece no canto
- **carreira**: Estagiário → Assistente Fiscal → Analista Jr. → Pleno → Sênior (18:00) → Coordenador → Gerente → Diretor Tributário → Sócio, pelo recorde; "PROMOVIDO" no meio da partida; a tela de morte diz quanto falta para o próximo cargo
- **metas salvas**: devolver 5 multas, esmagar 20 notas, entregar uma obrigação acessória, derrubar 3 Diários Oficiais, chegar às 18:00, 60 s sem dano, 500 documentos, build com 8 patches; aparecem no menu e na morte
- **power-ups** em hora e lugar fixos (40 s, depois a cada 45 s, coluna de luz): LIMINAR (imune 6 s), PRORROGAÇÃO (tudo devagar, menos você), ANISTIA (perdoa todas as notas da arena)
- cenário de miniatura: planilha impressa "APURAÇÃO_ICMS_v7_FINAL(2).xlsx" com marca-texto, mancha de café e caneta vermelha ("regra nova?!"); pilha de processos; mesa de madeira; caneca "MELHOR CONTADOR DO MUNDO"; monitor com "Excel (Não Respondendo)" e erro 539; teclado, calculadora com -0,01, grampeador, canetas, carimbo, post-its ("ligar pro contador!!"); janela com a cidade no pôr do sol
- luz quente de luminária com sombras dos inimigos e orbes na folha, pôr do sol pela janela, tone mapping ACES, vinheta
- assets montados com caixas e texturas desenhadas em canvas; os objetos usam luz (hemisférica + direcional) para ter volume, o cenário não; inimigo pisca vermelho inteiro ao levar tiro (`setFlash`)
- relógio 17:57 → 18:00 ("FIM DO EXPEDIENTE · hora extra não remunerada. continue.")
- tela de morte é um **auto de infração**: número, horário, motivo com artigo e inciso, tempo de serviço, documentos processados, versão do sistema, e se você fez hora extra
- mira mostra o nome do inimigo (`NF-e (rejeição 539)`, `auditor fiscal · 3 hp`, `Diário Oficial da União`)
- som sintetizado e posicional; trilha procedural de "musiquinha de espera" que perde a calma (bumbo aos 30 s, caixa aos 60 s), abafada na PRORROGAÇÃO
- tecla V (efeitos reduzidos), teto de 220 inimigos, recorde em localStorage

Testes em Edge headless: teste direcionado de cada mecânica (devolver multa, pisão, power-up, decreto com aviso/vigor/fim e multa da obrigação, versão do sistema, nome na mira, relógio) passou; bot que mira e pula: partidas de ~145–150 s, 8–10% do tempo sem munição. Prints conferidos. Nada disso substitui gente jogando.

## Plano

Sábado
- [x] trocar o tema para MALHA FINA (decretos, planilha, textos), guardar o ENXAME synthwave
- [x] primeiro feedback: "por que continuar jogando?" → patches na partida + carreira + metas
- [ ] **duas pessoas jogando sem explicação** (de novo, com a progressão), anotar onde travam (principalmente: leem o quadro do decreto?)
- [ ] jogar 10 min e ajustar o `CFG` (movimento, créditos, decretos, ondas)

Domingo
- [ ] testar em Chrome e Firefox de verdade (som posicional usa `setPosition`, que é antigo mas funciona nos dois)
- [ ] publicar o link e mandar para alguém jogar

Depois da jam
- [ ] mais decretos (a lista é só dados em `CFG.decrees`)
- [ ] replay/ranking
- [ ] jogar contra os chefes e ajustar vida/leque (`CFG.minister`, `CFG.president`); testado só em headless

Fora do escopo: fases, mais armas, menu, placar online, build, framework, testes.

Pesquisa de inspirações: `reports/Inspirações para o ENXAME.md` (notas em `research_notes/`).

## Problemas conhecidos

- cada tiro cria um `Mesh`; se a rajada pesar, trocar por `InstancedMesh` ou pool
- colisão tiro × inimigo é O(n·m); serve até algumas centenas
- tiro muito rápido pode atravessar inimigo em frame longo (sem varredura contínua)
- o inimigo não desvia de outro inimigo: eles se empilham
- laterais da folha (23 m) ficam mais perto que a borda do antigo círculo (30 m): mais quedas; se incomodar, aumentar `arenaHalfW` ou baixar `hurtKnock`
- sombras + texturas grandes: se pesar em máquina fraca, baixar `shadowMapSize` ou `maxPixelRatio`
