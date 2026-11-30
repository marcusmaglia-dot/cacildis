# Cacildis — Brainstorm

**Data de início:** 2026-11-30  
**Última atualização:** 2026-11-30 17:32

> **Status:** Fase de definição de regras e mecânicas (ainda não iniciar desenho/código).  
> **Documentos estruturados:** [passageiros.md](./passageiros.md) | [carangas.md](./carangas.md) | [motoras.md](./motoras.md) | [mapas.md](./mapas.md) | [diretrizes.md](./diretrizes.md)

---

## 1. Visão Geral do Projeto

- **Gênero:** Jogo de carrinhos / corrida urbana arcade e cômica com mecânica de motorista de aplicativo ("coopetição" — competição com momentos de cooperação obrigatória).
- **Plataforma:** 100% Web.
- **Modo:** Multiplayer.
- **Papel do Jogador:** Você é um taxista / motorista de aplicativo com um **carro financiado**, correndo contra o relógio para ganhar dinheiro, pagar o combustível, as parcelas e quitar o veículo.

---

## 2. Estilo Visual — Dois Modos Distintos

1. **Modo Mapa / Gameplay (Em Play):**
   - O carrinho no mapa em ação.
   - Estilo **Super Arcade**, inspirado em clássicos do **Atari (tipo *River Raid*)** — visão de cima (top-down) retrô, direto e responsivo.
2. **Modo Interação entre Personagens (Tirinha de HQ):**
   - As falas e interações entre os personagens acontecem no formato de **tirinha de HQ (História em Quadrinhos)**.
   - **Sem animação:** apenas várias fotos/imagens estáticas em sequência formando os quadrinhos.
   - *Exemplo:* Quando o personagem não completa a fase, desce do carro e vomita em uma sequência de **4 ou 5 quadrinhos**.

---

## 3. Objetivo, Financiamento, Mecânico e Combustível

### Objetivo Final
- **Você não é dono do carro — ele é financiado.**
- **Objetivo do jogo:** Chegar ao final da última fase (**Fase 14**) e **quitar o valor do carro**.

### Economia e Turnos
- **Volume de Corridas:** Número grande de passageiros disponíveis dentro do tempo de cada turno.
- **Taxa do App / Jogo:** Você pode oferecer a corrida por qualquer valor, mas **precisa pagar 50% para o jogo**.
- **Disputa de Corridas (estilo Uber):** Depende de **proximidade** e do **valor** (motorista pode oferecer mais barato para o passageiro esperar; passageiro também pode oferecer valor maior).

### Regra do Tacógrafo e Guincho
- É obrigatório chegar ao destino/garagem no fim do turno.
- Quem não chegar no tempo certo tem o carro **recolhido pelo guincho** porque está financiado no banco.
- Para liberar o carro para a próxima fase, é preciso usar o dinheiro acumulado para **pagar as parcelas e retirar o carro**.
- Ao falhar na fase, o personagem **desce do carro e vomita** (tirinha de HQ).

### Batidas, Mecânico e Cooperação entre Players
- **Colisão entre jogadores:** Um player pode bater no outro, mas **os dois ficam sem completar o mapa** (não é vantagem).
- **Conserto no Mecânico:**
  - Se um player bate o carro na fase, ele pode mandar para o mecânico e consertar (se tiver dinheiro).
  - Se estiver sem dinheiro, **o outro player (em partidas com 2+ jogadores) pode pagar o conserto**.
  - Se **ninguém tiver dinheiro suficiente**, **o jogo volta para a Fase 1**.
  - Se **dois players batem**, é necessário ter dinheiro para consertar **os dois carros** — senão, **volta para a Fase 1**.

### Combustível (Barra de Gasolina)
- O carro possui uma **barra de gasolina**.
- **Consumo proporcional à velocidade:** Quanto mais rápido anda, mais gasolina gasta.
- **Efeito da NAFTA®:** Deixa o carro **SUPER rápido**, mas faz a gasolina acabar muito mais rápido também.
- **Tanque na Reserva:**
  - Na **Fase 1**, a gasolina dura até o fim da fase.
  - Em **todas as outras fases**, o jogador começa com o **tanque na reserva** — precisa pegar 1 ou 2 passageiros para juntar dinheiro e **parar no posto para abastecer**.

---

## 4. Efeitos da Cachaça — Progressão por Fase

Ao completar cada fase, você toma uma cachaça com os amigos. Na fase seguinte, os reflexos pioram conforme a tabela:

| Fase | Efeitos nos Reflexos / Visão |
| :--- | :--- |
| **1** | Normal (sóbrio) |
| **2** | Visão levemente duplicada |
| **3** | Leve atraso nos freios |
| **4** | Leve atraso no volante |
| **5** | Leve atraso nos freios + visão duplicada |
| **6** | Visão levemente duplicada + atraso no volante |
| **7** | Objetos aparecem de repente na sua frente |
| **8** | Visão levemente duplicada + atraso nos freios + atraso no volante |
| **9** | Visão levemente duplicada + objetos aparecem de repente na sua frente |
| **10** | Visão duplicada + atraso nos freios + atraso no volante |
| **11** | Objetos aparecem de repente + atraso no volante |
| **12** | Objetos aparecem de repente + atraso nos freios |
| **13** | Visão duplicada + objetos aparecem de repente + atraso nos freios |
| **14** | Visão duplicada + objetos aparecem de repente + atraso nos freios + atraso no volante |

---

## 5. Mapa da Cidade, Trânsito e Navegação (Estilo Waze)

- **Navegação:** O mapa mostra os vários caminhos possíveis e indica dinamicamente a rota mais rápida até o próximo passageiro/destino (estilo Waze).
- **Eventos Dinâmicos Sincronizados:** Vias trancadas e obstáculos (tráfego intenso, acidentes, reforma na pista, etc.) são aleatórios e mudam durante a partida, **sempre idênticos para todos os players no mesmo instante**.

---

## 6. Passageiros — Elenco (~200 Personagens)

### Regras Gerais do Elenco
- **Nomes não-descritivos:** Todos têm nomes comuns de pessoas reais (nunca nomes que entreguem o poder).
- **Continuidade:** Cada personagem mantém sempre o mesmo nome e comportamento entre partidas, para o jogador decorar.
- **Proporção:** Cerca de **200+ personagens no total**, sendo:
  - **~80% Neutros (~160+ personagens):** Passageiros comuns sem vantagens nem desvantagens (variam em distância, valor da corrida e diálogos divertidos de HQ).
  - **~20% Especiais (~40 personagens):** Trazem vantagens, bônus financeiros ou atrasos/pegadinhas.

### Personagens Especiais Já Definidos
- **Jarbas** *(Policial Disfarçado)*: Aplica multas e **zera a grana que você ganhou**.
- **Gertrudes** *(Tia do Bolo de Festa)*: Carrega um bolo. Se dirigir muito rápido, o bolo vira, você perde pontos e ela fica brava e te esculacha.
- **Silva** *(Dono do Posto de Gasolina)*: Presenteia com **NAFTA®** (super velocidade, mas consumo altíssimo de gasolina).
- **Maria** *(Mãe com Bebê Superpoderoso)*: O bebê faz todos os outros carros da via saírem voando.
- **Anacleto** *(Pai do Acidentado)*: Segue a ambulância, furando todo o tráfego truncado.
- **Ipácio** *(Pai de Santo)*: Faz um ebó para Exú na encruzilhada e abre os caminhos — não pega mais engarrafamento naquela fase.
- **Arlindo** *(Padre da Paróquia)*: Benze o carro, fazendo os passageiros que pagam mais caro virem para você.
- **Cedelmo** *(Funcionário da Prefeitura)*: Sabe de todas as obras da cidade e te manda desviar antes de travar.

### Novos Personagens Especiais (Sugestões para o Brainstorm)

#### Vantagens / Bônus
- **Pedro** *(Esquecido da Maleta)*: Esquece uma maleta cheia de dinheiro no banco de trás ao descer — bônus alto em dinheiro se você não bater até o fim do turno.
- **Claudete** *(Síndica / Moradora do Condomínio)*: Libera um **atalho secreto por dentro do condomínio** dela, cortando metade do mapa e fugindo de vias trancadas.
- **Valdir** *(Organizador de Excursão / Rodízio)*: Leva você até um ponto onde há **4 passageiros esperando juntos (4x o valor)** de uma vez só.
- **Tereza** *(Frentista Amiga)*: Ao chegar no destino, passa no posto do primo e enche **50% do tanque de graça**.
- **Sebastião** *(Despachante)*: Dá um "jeitinho" e **reduz a taxa do app de 50% para 25%** nas próximas 2 corridas.
- **Lúcia** *(Mecânica)*: Dá uma revisada rápida no carro e garante **1 conserto gratuito** se você bater leve naquela fase.
- **Osvaldo** *(Radialista)*: Avisa no rádio com antecedência onde vai abrir a próxima **reforma ou acidente** no mapa antes do Waze atualizar.
- **Dona Nair** *(Vó Generosa)*: Paga o valor normal da corrida, mas dá uma **gorjeta gorda em dinheiro vivo** (livre da taxa de 50% do app!).

#### Atrasos / Desvantagens / Pegadinhas
- **Humberto** *(Passageiro Enrolado)*: Pede para "só dar uma passadinha rápida" no banco/lotérica no meio do trajeto, adicionando uma parada extra obrigatória antes do destino.
- **Cássia** *(Fiscal de Trânsito à Paisana / Caxias)*: Se você passar do limite de velocidade ou furar sinal/obstáculo, ela reclama e reduz sua avaliação/pagamento da corrida pela metade.
- **Jurema** *(Dona do Gato / Cachorro Solto)*: O bicho pula no volante do nada, dando uma puxada brusca na direção por 1 segundo.
- **Evaristo** *(Pão-Duro)*: No fim da corrida, diz que está sem troco no Pix/app e paga **30% a menos** do combinado (ou tenta pechinchar de novo).
- **Berenice** *(Com Muita Bagagem)*: Enche o porta-malas de tralha — o carro fica mais pesado, acelera mais devagar e gasta um pouco mais de gasolina.
- **Gerson** *(Soneca / Perdeu o Ponto)*: Dorme no banco de trás e só acorda depois que você já passou da rua, obrigando a dar a volta no quarteirão.

---

## 7. Ideias de Onboarding, Escolha de Personagens (Motoristas) e Carros

### A. Onboarding (Primeiros 60 segundos do jogador)
1. **Tirinha de HQ de Abertura (4 quadrinhos):**
   - Q1: Você assina o carnê do carro financiado no banco ("48x sem entrada!").
   - Q2: O gerente entrega a chave com o tanque quase vazio.
   - Q3: O celular toca o primeiro chamado do app.
   - Q4: Você liga o carro e entra direto na **Fase 1** (que já serve como tutorial jogável).
2. **Fase 1 como Tutorial Seguro:**
   - Única fase em que a gasolina dura até o fim, sem efeitos de cachaça e sem trânsito pesado.
   - Ensina na prática: aceitar corrida pelo preço, seguir a rota do Waze, abastecer no posto e voltar à garagem antes do apito do tacógrafo.

### B. Escolha de Motoristas (Personagem do Jogador)
Cada motorista tem um visual próprio para as tirinhas de HQ e um pequeno bônus passivo (sem quebrar o equilíbrio):
- **Zeca** *(O Veterano da Praça)*: Conhece os atalhos — pequena vantagem de velocidade em ruas secundárias.
- **Bia** *(A Boa de Papo)*: Passageiros aceitam esperar um pouco mais mesmo se você cobrar um pouco mais caro.
- **Tonhão** *(O Pé-de-Chumbo)*: Aceleração um pouco maior, mas gasta um pouco mais de gasolina.
- **Nena** *(A Econômica)*: Tanque rende ~10% a mais por litro.

### C. Escolha de Carros (Financiados)
Carros com preços/parcelas diferentes no financiamento (quanto melhor o carro, maior a parcela a quitar até a Fase 14):
- **Uno com Escada no Teto *(ou modelo inspirado clássico nacional)*:** Parcela barata, tanque pequeno, passa fácil em ruas estreitas e é super ágil.
- **Sedan Executivo:** Parcela média, tanque grande, atrai passageiros VIP com mais frequência, mas é mais pesado nas curvas.
- **Furgão / Kombi:** Parcela média-alta, consegue levar grupos (tipo os 4 passageiros juntos com menos penalidade), mas acelera devagar.
- **Esportivo Financiado em 60x:** Parcela altíssima! Velocidade máxima absurda, mas bebe gasolina feito louco e o prejuízo no mecânico é bem mais caro.

---

## 8. Infraestrutura de Jogo & Balanceamento (Visão Inicial)

Para um multiplayer 100% web com trânsito sincronizado e economia equilibrada, a arquitetura se divide em 3 camadas:

1. **Frontend (Navegador):** Renderiza o mapa estilo *River Raid*, a rota do Waze, o app de corridas e as tirinhas de HQ. Não decide regras (evita trapaças).
2. **Servidor de Jogo em Tempo Real (RAM / WebSockets):**
   - Funciona como o "árbitro" da partida (*server-authoritative*).
   - Mantém em memória (sem gravar no banco a cada segundo) a posição dos carros, o trânsito sincronizado para todos, o leilão de passageiros, combustível e o relógio do tacógrafo.
3. **Banco de Dados (Persistência e Balanceamento):**
   - Guarda contas/perfis, rankings, carros desbloqueados (ex.: Uno com Escada na Fase 10) e histórico de partidas.
   - **Tabelas de Balanceamento (Equalização):** Os números de parcelas, gasolina, mecânico e valores das corridas podem ficar em JSON versionado no servidor no início, ou em uma tabela no Banco de Dados para permitir ajustes ao vivo (*live tuning*) sem precisar republicar o código do jogo.

---

## 9. Pontos em Aberto / Próximos Passos

- [ ] Definir o valor total do financiamento e o valor médio das corridas/parcelas/gasolina/mecânico.
- [ ] Decidir como funciona a lista dos ~160 personagens neutros (gerador de nomes comuns + perfis/diálogos curtos de HQ).
- [ ] Definir como funciona a interface do celular/app enquanto dirige (botões rápidos de preço).
- [ ] Decidir como funciona o tempo das tirinhas de HQ no multiplayer (overlay rápido vs. pausa curta).

---

## 10. Histórico da Conversa

- **2026-11-30 16:07:** Criação do arquivo `cacildis_brainstorm.md`.
- **2026-11-30 16:10:** Ideia inicial: jogo de carrinhos multiplayer 100% web, tarefas no trajeto e mapa com rotas estilo Waze.
- **2026-11-30 16:29:** Tema de taxista/app estilo Uber (proximidade, preço, taxa de 50%), trânsito sincronizado, elenco de passageiros e cachaça entre fases.
- **2026-11-30 16:47:** Turnos com retorno obrigatório à garagem (tacógrafo), animação de vomitar ao falhar, nomes fixos para memória do player, tabela de cachaça (fases 2–14) e visual Atari *River Raid*.
- **2026-11-30 16:51:** Nomes não-descritivos, colisão prejudicando ambos, dois modos visuais (gameplay no mapa vs. tirinhas HQ estáticas de 4-5 quadrinhos).
- **2026-11-30 17:10:** Carro financiado (objetivo: quitar na fase final), guincho/parcelas ao atrasar, mecânico e cooperação entre players (ou volta à fase 1), barra de gasolina + tanque na reserva + consumo da NAFTA®, definição de nomes (Silva, Gertrudes, Maria, Anacleto), meta de ~200 personagens (80% neutros), novos personagens especiais e ideias de onboarding, motoristas e carros.
- **2026-11-30 17:32:** Criação das tabelas estruturadas em `passageiros.md` (incluindo Ipácio, Arlindo e Cedelmo), `carangas.md` (Elétrico, 1.0, Sedan, Kombi, Esportivo, Uno com Escada na Fase 10 e Tesla Roadster com 3 pulos), `motoras.md` e `mapas.md`.
- **2026-11-30 17:35:** Alinhamento sobre infraestrutura de jogo multiplayer web: servidor autoritativo em tempo real (RAM/WebSockets) + banco de dados para perfis, desbloqueios e tabelas de balanceamento (equalização).
- **2026-11-30 17:41:** Criação do arquivo `diretrizes.md` com as diretrizes técnicas e de infraestrutura em 3 camadas.
- **2026-11-30 17:44:** Criação do `README.md` (apresentação comercial/lúdica, arte Atari + HQ, jogabilidade e stack TypeScript/HTML5 Canvas/Node.js+WebSockets/PostgreSQL) e publicação em repositório privado no GitHub (`cacildis`).
