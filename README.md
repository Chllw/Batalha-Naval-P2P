# Batalha Naval (P2P)

Um jogo de batalha naval multiplayer ponto a ponto (P2P) em Python usando sockets UDP/TCP.

## Estrutura
   ```bash
 src/
   └── main.py
   ├── jogo.py
   ├── jogador.py
   └── rede.py
   ```
## Como rodar

1. Clone o projeto:
   ```bash
   git clone https://github.com/Chllw/Batalha-Naval-P2P.git
   ```
2. Entre no diretório:
   ```bash
   cd Batalha-Naval-P2P
   ```
3. Execute o jogo no terminal:
   ```bash
   python -m batalha_naval.main
   ```
## Funcionalidade

- Conexão via broadcast UDP
- Comunicação TCP entre jogadores
- Controle de turnos e pontuação
- Tabuleiro gerado automaticamente
