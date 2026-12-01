# Design de roguelites twin-stick e arena survival: o que funciona e o que falha (aplicado ao ENXAME)

Nota de método: a pesquisa foi curta (cerca de 15 chamadas). Muitas fontes são resumos de busca ou reviews secundários. Itens sem fonte primária estão marcados. Várias afirmações sobre "retenção" são opinião de blog, não dado.

## Nuclear Throne: game feel, drops de munição, restart, críticas

### Takeaway
A Vlambeer ensina a empilhar muitos ajustes pequenos de feedback (tremor de tela direcional, efeitos de morte). A munição do Nuclear Throne é escassa de propósito, e os drops somem rápido para forçar movimento. A principal crítica é a variância (sorte de drops e de armas) e picos de dificuldade. Para o ENXAME, orbes de munição que expiram são coerentes com isso, mas é preciso evitar runs sem munição por azar.

### Cited Findings
- Na palestra "The Art of Screenshake" (Jan Willem Nijman), o método é partir de um jogo sem graça e fazer cerca de 30 pequenos ajustes, cada um melhorando um pouco. Um exemplo é tremer a tela levemente na direção oposta ao tiro do jogador. Outro é 33% de chance de o inimigo explodir inofensivamente ao morrer. — [Game Developer](https://gamedeveloper.com/design/vlambeer-co-founder-shares-advice-on-building-better-action-games)
- Um blog sobre game feel descreve a técnica no estilo Nuclear Throne: a câmera recua 6 px contra a direção da mira e soma 4 ao valor de screenshake, que decai rápido. Fonte secundária, não é a palestra. — [Infovore, Making Game "Feel"](https://infovore.org/?p=5275)
- A palestra completa (vídeo ou slides) não foi encontrada nos resultados, então os detalhes além desses resumos não estão verificados. — [resultados de busca citados acima](https://itch.io/post/1666994)
- A munição é finita e o máximo armazenável por tipo é baixo, por design. Os pickups de munição e vida somem pouco depois de cair, o que mantém o jogador em movimento. — [Destructoid](https://destructoid.com/reviews/review-nuclear-throne)
- Drops de inimigos são pouco confiáveis. Há um baú de munição/arma por fase, e o baú fica indefinidamente. Os drops de arma são aleatórios. — [Game Informer, preview](https://gameinformer.com/games/nuclear_throne/b/pc/archive/2013/11/21/vlambeers-new-game-has-inventive-weapons-hectic-combat-and-an-unforgiving-difficulty)
- A dependência de sorte aparece em reclamações. Um jogador comenta que em algumas runs sobra munição e em outras nunca cai nada (comentário anônimo, anedótico). — [itch.io comment](https://itch.io/post/2338934)
- Visões mais brandas: Giant Bomb diz que a munição raramente é grande preocupação, e a PC Gamer diz que há uniformidade suficiente entre runs para planejar. — [Giant Bomb user review](https://Www.giantbomb.com/nuclear-throne/3030-41999/user-reviews/2200-29620/); [PC Gamer](https://pcgamer.com/nuclear-throne-review)
- Críticas de dificuldade: salto estranho de dificuldade na Frozen City (Destructoid) e curva "brutal" (Pocket Gamer). — [Destructoid](https://destructoid.com/reviews/review-nuclear-throne); [Pocket Gamer](https://www.pocketgamer.com/articles/068705/r/)
- Mitigação dentro do jogo: mutações que aumentam drops de vida e munição. — [Softpedia](https://www.softpedia.com/reviews/games/pc/nuclear-throne-review-497320.shtml)

### Inferences
- Recuo de câmera na direção oposta ao tiro mais pequenos ajustes de efeito cabem no ENXAME (parte de "efeitos", que Claude pode mexer). Tudo em `CFG`.
- Em 3D em primeira pessoa, "px de câmera" vira graus ou metros de deslocamento da câmera. Os valores 6 e 4 não se transferem diretamente.
- Orbes que expiram forçam o jogador a se mover em direção ao perigo, o que cria tensão. Como as waves são determinísticas, o ENXAME pode ajustar a economia para ser previsível, o que evita a crítica de RNG do Nuclear Throne. Isso é inferência minha, sem fonte.
- Garantir um mínimo de munição (por exemplo, o último inimigo de cada wave sempre dropa) evita o "azar sem munição". Sugestão, não validada.

### Gaps
- Não encontrei a palestra de screenshake em transcrição, nem números oficiais de drop rate do Nuclear Throne.
- Não encontrei fonte sólida sobre crashes e performance do Nuclear Throne.
- Não encontrei análise específica da legibilidade do elenco de inimigos do Nuclear Throne.
- Não encontrei fonte sobre o tempo de restart do Nuclear Throne (a ideia de restart rápido veio de outras fontes abaixo).

## Enter the Gungeon: padrões de balas, telegraph, dodge roll, críticas

### Takeaway
O Gungeon usa padrões de balas expressivos e legíveis. Mira direto no jogador, mas evita combinações que sobrecarregam. O dodge roll com i-frames deixa atravessar balas. Salas feitas à mão deixam o jogo mais justo que as totalmente geradas. Sobre cor das balas (rosa), não achei fonte primária.

### Cited Findings
- O dodge roll foi a primeira mecânica não-tiro adicionada. Foi emprestado de Dark Souls, e seus i-frames permitem lidar com padrões densos sem apenas desviar. A equipe não conseguia lembrar de uma build jogável sem ele. — [Game Developer Q&A](https://gamedeveloper.com/design/q-a-the-guns-and-dungeons-of-i-enter-the-gungeon-i-)
- Os desenvolvedores admitem que pode ser difícil demais para alguns, e dizem que dá para vencer com a arma inicial. Salas desenhadas à mão foram mais divertidas e justas que as totalmente geradas. Virar mesas apaga balas inimigas num raio pequeno. — [Game Developer Q&A](https://gamedeveloper.com/design/q-a-the-guns-and-dungeons-of-i-enter-the-gungeon-i-)
- "Balas inteligentes": rastreiam a posição do jogador e de outras balas, o que permite mirar mais ataques no jogador sem combinações esmagadoras. Padrões expressivos importam mais que movimento pixel-perfect. — [AV Club](https://www.avclub.com/what-other-games-can-learn-from-the-bullet-hell-ge)
- Jogadores reconhecem padrões bem, mas reagem mal a ameaças caóticas. Padrões grandes e "conectados" são mais fáceis de desviar que poucas balas independentes. Ataques de mira direta são limitados em bullet hell clássico porque podem criar situações sem saída. — [AV Club](https://www.avclub.com/what-other-games-can-learn-from-the-bullet-hell-ge)
- Em Furi, arenas grandes demais deixavam o personagem rápido desviar fácil demais, e a equipe restringiu o tamanho da arena dinamicamente. — [AV Club](https://www.avclub.com/what-other-games-can-learn-from-the-bullet-hell-ge)
- Comentários de usuários dizem que balas parecidas se misturam e prejudicam a leitura, e que tons diferentes ajudariam a distinguir comportamentos. Opinião de usuário, não do estúdio. — [Gamegeeker review e itch.io comments via busca](https://gamegeeker.com/games/enter-the-gungeon-311690/review)
- Reviews dizem que ataques são telegrafados e geralmente fáceis de esquivar, sem parecer injustos. — [TV Tropes](https://tvtropes.org/pmwiki/pmwiki.php/YMMV/EnterTheGungeon); [Shacknews](https://www.shacknews.com/article/94140/enter-the-gungeon-review-high-caliber)

### Inferences
- No ENXAME, em primeira pessoa e com Quake movement, o equivalente ao i-frame do roll são os i-frames pós-dano e o próprio movimento. Projétil lento e grande do shooter (telegrafado em 0,6 s) é "padrão legível" no sentido do AV Club.
- Mira direta do shooter é o caso que o AV Club alerta que pode gerar situação sem saída. Mitigações: projétil lento (já previsto), alvo com antecipação limitada, e limite de quantos shooters atiram ao mesmo tempo (ver token do Doom abaixo).
- Cor: usar uma cor única e contrastante para projétil inimigo, distinta de todo o resto, e nunca reutilizar essa cor em orbe ou efeito.

### Gaps
- Não achei crítica sistemática de "bullet sponge", picos de dificuldade ou RNG de itens do Gungeon com fonte confiável. Só os reviews genéricos.
- Não achei explicação oficial das cores rosa e azul das balas.
- Não achei números oficiais de duração de i-frame do roll.

## Frameworks de design de inimigos: papéis, telegraph, mortes justas

### Takeaway
Poucos arquétipos legíveis, cada um com comportamento e animação distintos, e limites de ataques simultâneos (tokens) para evitar sobrecarga. Telegraph claro com linguagem visual consistente faz o jogador culpar a si mesmo. Complexidade deve entrar gradualmente.

### Cited Findings
- O Doom 2016 usa 16 arquétipos de IA com comportamentos e animações distintos para leitura rápida. Demônios à distância mantêm posição e atacam de longe, enquanto o Pinky investe para atropelar. — [Game Developer, Cyber Demons](https://www.gamedeveloper.com/design/cyber-demons-the-ai-of-doom-2016-)
- Sistema de tokens: cada tipo de ataque (corpo a corpo, à distância, carregado) tem um pool limitado de tokens. O inimigo pede um antes de atacar e devolve depois, e o número varia por dificuldade, o que limita quantos atacam ao mesmo tempo. — [Game Developer, Cyber Demons](https://www.gamedeveloper.com/design/cyber-demons-the-ai-of-doom-2016-)
- A precisão dos demônios cai conforme o jogador se move mais rápido. A IA não começa novo ataque antes de terminar o atual. — [Game Developer, Cyber Demons](https://www.gamedeveloper.com/design/cyber-demons-the-ai-of-doom-2016-)
- Os desenvolvedores chamam os inimigos de "peças de xadrez" que empurram o jogador pelo espaço. Evitam pontos onde se possa kitar inimigos o encontro inteiro. — [PC Gamer / Fandom via busca](https://www.fandom.com/articles/doom-eternal-marty-stratton-hugo-martin)
- Em Doom Eternal, o recurso de munição e vida é ligado a ações agressivas (glory kill, motosserra), o que mantém o jogador avançando. — [Game Developer](https://www.gamedeveloper.com/design/the-aggressive-resource-management-of-i-doom-eternal-i-) (título citado em busca; conteúdo não lido)
- Regras de legibilidade: telegrafar com gestos grandes, cor e som. Manter linguagem visual consistente ("se brilha vermelho, o resultado é sempre o mesmo"). Dano proporcional ao perigo percebido. Não sacrificar legibilidade para subir dificuldade. Ensinar padrões de um inimigo antes de combiná-lo com outros. — [Game Developer, Designing for difficulty readability](https://gamedeveloper.com/blogs/designing-for-difficulty-readability-in-arpgs)
- Telegraphs legíveis e com tempo suficiente fazem o jogador tratar o dano como erro próprio (fonte de blog de baixa autoridade). — [Bugnet via busca](https://bugnet.io/blog/how-to-design-enemy-attack-telegraphs)
- Hades: telegraphs são comunicados por movimento, postura e tempo, não escondidos atrás de efeitos. Crítica ao Hades II: raios de ataque difíceis de ler e excesso de animações de onda. — [Nex-3, Hades II legibility](https://nex-3.com/blog/hades-ii-has-a-legibility-problem/)
- Não confirmei que haja uma palestra GDC de Hugo Martin ou Marty Stratton sobre Doom 2016. A palestra de combate do Doom 2016 no GDC 2018 foi de Kurt Loudy e Jake Campbell. — [Game Developer, busca](https://www.gamedeveloper.com/design/q-a-evolving-the-combat-design-of-id-software-s-i-doom-eternal-i-)

### Inferences
- Papéis do ENXAME: enxame = pressão e perseguição, shooter = controle de espaço a distância, gerador = prioridade de alvo que cria urgência. Combinar papéis é o que gera pressão: o enxame força a se mover e o shooter pune o movimento previsível (círculos). Gerador força sair do abrigo. Isso é inferência; este arquivo não traz fonte direta para essa combinação.
- Token simples para shooters (máximo de N projéteis inimigos no ar ou N shooters em fase de carga) é barato de fazer. Mas é comportamento de inimigo, que é território do Davi. Só sugerir.
- Telegraph de 0,6 s com crescimento visual e som é coerente com as regras acima (gesto grande, som, consistência). Garantir que o som tenha direção (3D/pan) para ataques fora da tela, o que é crítico em primeira pessoa.
- Em primeira pessoa o jogador não vê o que está atrás. Um indicador direcional de dano ou de projétil vindo de trás reduz mortes "injustas". Sugestão minha, sem fonte.

### Gaps
- Não li o conteúdo do artigo sobre Doom Eternal de recursos nem a palestra de Loudy e Campbell.
- Não encontrei fonte sobre inimigos spawner/summoner especificamente (prioridade de alvo, taxa de spawn justa).
- Não encontrei fonte quantificando duração ideal de telegraph (em milissegundos) com autoridade. O 0,6 s do projeto não tem validação externa aqui.

## Jogos de pontuação por tempo: retenção, restart, tela de morte, determinismo

### Takeaway
Restart instantâneo é o ponto mais citado e o mais barato. Mortes devem ensinar algo concreto. Super Hexagon é o exemplo clássico de sessão curta com restart instantâneo e dificuldade alta.

### Cited Findings
- Super Hexagon: o restart instantâneo foi parte do ajuste deliberado de Cavanagh, e a música recomeça em ponto aleatório. A velocidade de restart explicaria por que o jogo foi primeiro para iPhone (sessões curtas). — [Engadget](https://www.engadget.com/2012-09-21-terry-cavanagh-goes-inside-super-hexagon.html)
- Reviews dizem que a dificuldade é muito alta, e que a curva em certo ponto fica difícil demais. — [Waltorious](https://waltoriouswritesaboutgames.com/2014/11/12/six-sided-sadism-super-hexagon/); [Droidgamers](https://www.droidgamers.com/reviews/super-hexagon-review-a-devilishly-hard-game-that-s-not-meant-for-the-faint-hearted/)
- Tempo menor para voltar à ação aumenta a chance de tentar de novo (exemplos: Risk of Rain 2, Slay the Spire, Vampire Survivors). Opinião de blog. — [feedme.design via busca](https://www.feedme.design/why-we-cant-stop-playing-these-roguelites) (página retornou 404 ao buscar; só o resumo da busca)
- Restart bom parece o próximo momento do jogo, e pode parecer lento se a página engasgar ou recarregar assets. — [dotgg via busca](https://dotgg.gg/the-one-more-try-effect-why-instant-restarts-make-browser-games-so-replayable/) (403 ao buscar; só o resumo da busca)
- Uma morte bem desenhada ensina algo concreto, como reconhecer a armadilha que matou. — [wasdland via busca](https://www.wasdland.com/articles/roguelikes-as-therapeutic-art-the-cathartic-power-of-starting-over-jd2kvr)
- Jogadores reclamam de ter de recarregar tela ou rever intro após morrer. — [itch.io post](https://itch.io/post/1094685); [Game Developer](https://gamedeveloper.com/design/death-in-gaming-roguelikes-and-quot-rogue-legacy-quot-)

### Inferences
- Tela de morte do ENXAME (inferência, sem fonte direta): tempo vivo, recorde pessoal (localStorage), o que matou (swarm, projétil de shooter, queda da borda, dano de gerador) e botão ou tecla de reiniciar imediato. A wave em que morreu também ajuda no aprendizado com waves determinísticas.
- Waves com seed fixa permitem maestria e comparação entre jogadores (dica de wave 3 "gerador à esquerda"). Isso reforça o motivo de ter a seed fixa visível ou o tempo de cada wave no HUD.
- Reiniciar sem recarregar assets nem esperar fade longo: reutilizar a cena e resetar o estado.
- Marcador de recorde pessoal no HUD durante a run (por exemplo, aviso ao passar do melhor tempo) é uma técnica de feedback barata. Não encontrei fonte; é prática comum, não citada aqui.

### Gaps
- Não achei dados sobre ghost, leaderboard ou retenção quantitativa. As fontes de retenção são opinião de blog.
- Não achei fonte sobre problema de "início chato para veterano" nem sobre rampa longa antes da diversão. Inferência: começar com poucos inimigos em poucos segundos e escalar rápido.

## Por que jogos de jam e arena shooters web recebem feedback ruim

### Takeaway
Os problemas mais citados em postmortems de itch.io: controles pouco claros, tutorial ausente ou feito às pressas, dificuldade alta, e builds web que se comportam diferente da nativa. Pointer lock e Esc são fonte de atrito específica para FPS no navegador.

### Cited Findings
- Controles sem instrução in-game e com teclas pouco intuitivas em jogo de navegador. — [itch.io devlog Neon Impaler](https://itch.io/devlog/693198/mini-jam-postmortem.amp)
- Equipe sabia que os controles eram ruins e só consertou depois da jam. — [itch.io devlog](https://itch.io/devlog/494324/tightening-controls.amp)
- Estado pausado aguardando tecla passou despercebido, e entrada ambígua confundiu; o autor diz que um prompt rápido ajudaria. — [itch.io devlog GGJ](https://itch.io/devlog/874818/lessons-i-learned-from-my-ggj-game.amp)
- A maioria dos jogadores pula a página do itch.io e vai direto ao jogo, então a orientação precisa estar dentro do jogo. — [itch.io devlog Blastsmith](https://itch.io/devlog/94156/crafting-blastsmith-4-things-that-went-right-and-4-things-that-went-wrong.amp)
- Um postmortem teve como lição principal reduzir a dificuldade. — [itch.io devlog Sprout](https://itch.io/devlog/229795/postmortem-for-sprout.amp)
- Falta de playtest; desenvolvedores se acostumam com os próprios controles. Um testador externo já ajuda muito. — [itch.io comment](https://itch.io/post/15562202)
- Builds web quebraram no export (estado, threads, carregamento) e o middleware de áudio não funcionou bem no navegador. — [itch.io devlog GMTK 2025](https://itch.io/devlog/1003353/gmtk-game-jam-2025-post-mortem-when-everything-breaks-and-how-to-fix-it.amp); [Sprout](https://itch.io/devlog/229795/postmortem-for-sprout.amp)
- Pointer lock: exige gesto do usuário. Re-travar logo após o unlock pode gerar erro no Chrome. Esc usado como menu gera prompts repetidos. O re-lock após Esc pode ter lag do mouse. — [Unity forum](https://discussions.unity.com/t/pointer-lock-fails-on-published-version-of-webgl-game-on-chrome-but-not-firefox/1700053); [Construct forum](https://www.construct.net/en/forum/construct-3/general-discussion-7/pointer-lock-prompts-187738); [PlayCanvas forum](https://forum.playcanvas.com/t/pointer-lock-mouse-lag/31744)
- Guia de pointer lock para FPS: [web.dev](https://web.dev/articles/pointerlock-intro?hl=en)

### Inferences
- Tela inicial "Clique para jogar" que captura o mouse, mostra WASD, mouse, pulo e tiro em texto grande, e some quando a run começa. Ao perder o lock (Esc), pausar e mostrar "Clique para continuar" em vez de deixar o jogo rodando.
- Primeiro minuto fácil: wave 1 só com poucos swarms, e introduzir shooter e gerador depois de o jogador ter aprendido movimento e tiro (princípio de introdução gradual do artigo de legibilidade).
- Áudio: o AudioContext só inicia após gesto, então iniciar no clique de "jogar". Áudio ausente é queixa comum em jam, mas não achei fonte específica; os resultados citaram apenas problemas de áudio no navegador.
- Testar em Chrome e Firefox na versão publicada e em um monitor de alta taxa de atualização (movimento com delta time). Sugestão baseada no resumo de busca do Bugnet, sem leitura direta.

### Gaps
- Não achei comentários reais de itch.io sobre arena shooters em primeira pessoa especificamente; as fontes são postmortems genéricos de jam.
- Não achei dados quantitativos (taxa de abandono no primeiro minuto).
- Não consegui ler Steam negative reviews, Reddit nem GMTK; a pesquisa não cobriu essas fontes.
