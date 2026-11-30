# Cacildis — Diretrizes Técnicas e de Infraestrutura (`diretrizes.md`)

Este documento define as diretrizes de arquitetura para um jogo **multiplayer 100% web**, com sincronização em tempo real e balanceamento centralizado ("equalização das jogadas").

---

## 1. Arquitetura em 3 Camadas

### 1. Frontend (Navegador / Cliente)
- **Responsabilidade:** Apenas renderizar a interface e capturar os comandos do jogador (acelerar, frear, virar, aceitar corrida, definir preço, abastecer).
- **Dois modos de exibição:**
  - **Modo Mapa (Gameplay):** Renderização estilo *Super Arcade* (Atari / *River Raid*), rota dinâmica estilo Waze, HUD do tacógrafo e barra de gasolina.
  - **Modo HQ (Interações):** Exibição de sequências de imagens estáticas (4 a 5 quadrinhos) para falas e eventos.
- **Regra de Segurança:** O cliente **não** calcula dinheiro, combustível, colisões nem sorteia passageiros ou trânsito. Ele envia intenções ao servidor e exibe o estado oficial recebido.

### 2. Servidor de Jogo em Tempo Real (Memória RAM / WebSockets)
- **Papel:** Funciona como o **árbitro autoritativo** (*server-authoritative*) de cada partida.
- **O que roda em memória (sem gravar no banco a cada segundo):**
  - Posição e velocidade dos carros.
  - **Sincronização Global do Mapa:** Sorteio e atualização simultânea de vias trancadas, acidentes, reformas e engarrafamentos (todos os jogadores veem as mesmas mudanças no mesmo instante).
  - Sistema de disputa/leilão de passageiros (proximidade + preço ofertado).
  - Relógio do turno (tacógrafo), consumo de gasolina/NAFTA® e detecção de colisões.
- **Motivo:** Garantir resposta instantânea (baixa latência) e evitar trapaças ou dessincronização entre os jogadores.

### 3. Banco de Dados (Persistência + Equalização)
- **Persistência (o que é salvo de forma permanente):**
  - Contas e perfis dos jogadores.
  - Rankings e histórico de partidas (ex.: quem quitou o carro e em quantas fases).
  - Desbloqueios de progressão (ex.: liberar o **Uno com Escada** ao atingir a **Fase 10**).
- **Tabelas de Balanceamento (Equalização das Jogadas):**
  - Armazena os parâmetros numéricos do jogo: valor das parcelas por veículo, consumo de combustível, tempo de abastecimento, custo de mecânico, taxa do app (50%), duração dos turnos e faixa de valores das corridas.
  - **Funcionamento:** No início de cada partida/fase, o servidor carrega esses parâmetros do banco (ou de uma configuração centralizada). Isso permite ajustar e equilibrar o jogo (*live tuning*) sem precisar alterar ou republicar o código principal.

---

## 2. Fluxo Resumido de uma Partida

1. O servidor carrega os **parâmetros de balanceamento** do Banco de Dados.
2. Os jogadores escolhem **motorista** (`motoras.md`) e **veículo financiado** (`carangas.md`) dentro do que está desbloqueado em seu perfil.
3. Durante o turno, toda a lógica de trânsito, Waze, corridas (`passageiros.md`), combustível e tacógrafo roda em **memória no Servidor em Tempo Real**, enviando atualizações via **WebSocket** para o navegador de cada jogador.
4. Ao final da fase (garagem, guincho ou conserto/reset para a Fase 1), o resultado financeiro e eventuais desbloqueios são registrados no **Banco de Dados**.

