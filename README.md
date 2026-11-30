# 🚕 Cacildis

> **Você assinou o carnê do carro em 48x sem entrada. O tanque está na reserva. O aplicativo não para de tocar. E seus amigos já estão chamando para a próxima cachaça.**

**Cacildis** é um jogo **multiplayer 100% web** de corrida urbana, estratégia e caos cômico, onde você é um motorista de aplicativo tentando sobreviver a **14 turnos** alucinantes para **quitar o financiamento da sua caranga** antes que o guincho leve tudo embora.

---

## 🎮 A Jogabilidade: Corrida, Leilão e "Coopetição"

No **Cacildis**, não vence apenas quem acelera mais — vence quem sabe negociar, decorar passageiros, gerenciar gasolina e voltar inteiro para a garagem:

- **Disputa de Corridas (Estilo App):** Os chamados aparecem para todos os jogadores. Quem leva o passageiro depende da **proximidade** e do **preço** que você cobra (faça mais barato e o passageiro te espera — mas lembre-se: **50% de toda corrida vai para a taxa do jogo!**).
- **Waze Caótico e Sincronizado:** O mapa mostra os caminhos possíveis e a rota mais rápida até o próximo destino. A qualquer momento, **engarrafamentos, acidentes e reformas na pista** surgem aleatoriamente — e **todos os jogadores recebem as mesmas mudanças no mapa no mesmo instante**.
- **Tacógrafo e Guincho:** Quando o tempo do turno acaba, você **precisa estar dentro da sua garagem**. Se atrasar, o tacógrafo entrega sua posição, o **guincho recolhe o carro financiado** e você terá que gastar dinheiro para pagar as parcelas e retirá-lo.
- **Tanque na Reserva:** A partir da Fase 2, você começa todo turno na reserva. Quanto mais rápido dirige, mais gasolina gasta. Precisa fazer corridas rápidas para ter dinheiro e parar no posto antes de ficar a pé.
- **Mecânico Cooperativo (ou Volta Tudo para a Fase 1!):** Bater no adversário não dá vantagem — prejudica os dois. Se você bater o carro e não tiver dinheiro para o mecânico, **o outro jogador pode pagar seu conserto**. Se ninguém tiver dinheiro... **o jogo inteiro volta para a Fase 1!**

---

## 🍺 Dificuldades e Desafios: Cachaça, Pegadinhas e ~200 Passageiros

Ao completar cada fase, você comemora tomando uma cachaça com os amigos. O problema? **Na fase seguinte, seus reflexos pagam o preço:**
- **Fases iniciais:** Visão levemente duplicada, leve atraso nos freios ou atraso no volante.
- **Fases intermediárias e finais:** Objetos passam a surgir de repente na sua frente, combinando com visão duplicada e comandos atrasados até a **Fase 14** (o teste supremo da ressaca).
- **Derrota com estilo:** Não completou a fase? Seu motorista desce do carro e vomita!

### Passageiros Inesquecíveis (e Nomes Comuns!)
São **mais de 200 personagens** com nomes comuns do dia a dia (sem pistas óbvias no nome — você aprende e decora quem é quem jogando!):
- **Jarbas** *(Policial Disfarçado)*: Dá o flagra, aplica multa e **zera toda a sua grana**.
- **Gertrudes** *(Tia do Bolo)*: Se você correr demais, o bolo vira no banco de trás e ela te esculacha.
- **Silva** *(Dono do Posto)*: Te presenteia com **NAFTA®** — velocidade absurda, mas o tanque seca num piscar de olhos.
- **Maria** *(Mãe do Bebê Superpoderoso)*: O bebê faz todos os outros carros da via saírem voando.
- **Anacleto** *(Pai do Acidentado)*: Segue a ambulância e fura todo o tráfego truncado.
- **Ipácio** *(Pai de Santo)*: Faz um ebó na encruzilhada e abre os caminhos — zero engarrafamento pelo resto da fase.
- **Arlindo** *(Padre da Paróquia)*: Benze o carro e atrai passageiros que pagam muito mais caro.
- **Cedelmo** *(Funcionário da Prefeitura)*: Sabe de todas as obras da cidade e te manda desviar antes do trânsito travar.

### Carangas Financiadas
Escolha entre **Carro 1.0**, **Elétrico** (barato de manter, mas demora uma eternidade para carregar), **Sedan Executivo** (atrai VIPs), **Kombi/Furgão** (8 lugares para levar excursões), **Esportivo** (velocidade máxima e prejuízo máximo), **Tesla Roadster** (com **3 pulos** para saltar obstáculos!) e o lendário **Uno com Escada** (desbloqueado apenas na Fase 10).

---

## 🎨 Arte e Direção Visual: Dois Mundos em Um Jogo

O **Cacildis** combina **duas linguagens visuais totalmente diferentes**:

1. **Modo Mapa (Em Play) — Super Arcade Retrô:**
   - Inspirado diretamente nos clássicos do **Atari (estilo *River Raid*)**.
   - Visão de cima (top-down), leitura instantânea, cores marcantes e foco total na agilidade do volante e nas rotas do Waze.
2. **Modo Interação (Tirinhas de HQ):**
   - Todas as falas, esculachos, flagras e reações dos personagens acontecem no formato de **tirinha de História em Quadrinhos**.
   - **Sem animação:** sequências rápidas de **4 ou 5 imagens estáticas em quadrinhos**, trazendo humor gráfico e personalidade própria para cada motorista e passageiro.

---

## 🛠️ Infraestrutura e Tecnologias

Para rodar **100% no navegador** com trânsito sincronizado e economia equilibrada entre vários jogadores, o projeto adota uma **arquitetura autoritativa em 3 camadas**:

### Stack Tecnológica Planejada
- **Linguagem Principal (Full-Stack):** **TypeScript** — tipagem estática compartilhada entre cliente e servidor, garantindo que as regras de física, contratos de rede e dados dos ~200 passageiros sejam consistentes de ponta a ponta.
- **Frontend & Renderização:** **HTML5 Canvas** com **Phaser** (ou **PixiJS**) — entrega 60 FPS leves no navegador, ideal para o visual arcade top-down, efeitos visuais da cachaça (como visão duplicada) e sobreposição rápida das tirinhas de HQ e do app de corridas.
- **Backend em Tempo Real:** **Node.js** + **WebSockets** (**Colyseus** ou **Socket.io**) — servidor autoritativo (*server-authoritative*) rodando o estado da partida **em memória RAM**. Ele é o árbitro que sincroniza os bloqueios do mapa, calcula colisões, controla o tacógrafo e resolve o leilão de passageiros sem lag e sem brechas para trapaça.
- **Banco de Dados (Persistência & Equalização):** **PostgreSQL** (com **Redis** opcional para sessões/filas) — armazena perfis de jogadores, rankings, desbloqueios (como o Uno com Escada na Fase 10) e as **tabelas de balanceamento** (*live tuning*), permitindo equalizar preços de parcelas, consumo de gasolina e tarifas das corridas sem precisar republicar o código do jogo.

---

## 📄 Documentação de Design (GDD / Brainstorm)

- [cacildis_brainstorm.md](./cacildis_brainstorm.md) — Visão geral, regras completas e tabela da cachaça (Fases 1–14)
- [diretrizes.md](./diretrizes.md) — Diretrizes técnicas e arquitetura em 3 camadas
- [passageiros.md](./passageiros.md) — Elenco de passageiros especiais e estrutura dos neutros
- [carangas.md](./carangas.md) — Tabela comparativa dos veículos financiados
- [motoras.md](./motoras.md) — Perfis e passivas dos motoristas
- [mapas.md](./mapas.md) — Conceitos de cidades, vias e obstáculos
