# Pong 3D Multiplayer

> Uma implementação de **Pong em 3D** na **Godot Engine** com suporte a **2 jogadores locais**, **multiplayer online/LAN via ENet**, **poderes (*power-ups*)** na arena e **chat de voz (*push-to-talk*)**.

**Versão do Godot:** Godot 4.8 (`Mobile`)

![Gameplay de Pong 3D Multiplayer](docs/media/gameplay.png)

## Capturas de tela

| Menu principal | Partida 3D em andamento |
|---|---|
| ![Menu principal](docs/media/menu.png) | ![Partida 3D](docs/media/gameplay.png) |

## Sobre o jogo

- **Modos de jogo:** partida **Local** (2 jogadores no mesmo teclado) ou **Multiplayer** em rede (Host/Cliente usando o sistema nativo de `ENetMultiplayerPeer` e RPCs da Godot em [`Login.gd`](Main/Login.gd) e [`jogo.gd`](Main/jogo.gd)).
- **Poderes na arena ([`Main/Poderes/`](Main/Poderes/)):** itens coletáveis que surgem dinamicamente ([`AreaSpawnPoderes.gd`](Main/Poderes/AreaSpawnPoderes.gd)) para **Acelerar** ([`Acelerar.tscn`](Main/Poderes/Acelerar.tscn)) ou aplicar **Lentidão** ([`Lentidao.tscn`](Main/Poderes/Lentidao.tscn)).
- **Chat de voz (*Push-to-Talk*):** captura e transmissão de áudio via microfone em [`microphone.gd`](Main/microphone.gd) + controle de volume em [`TelaDeSom.gd`](Main/TelaDeSom.gd).
- **Trilha sonora e efeitos:** músicas retrô (Juhani Junkala) e efeitos sonoros em [`resources/`](resources/).

## Controles

| Ação | Jogador 1 (ou Online) | Jogador 2 (Local) |
|---|---|---|
| Mover para cima | `W` | `Seta para cima` |
| Mover para baixo | `S` | `Seta para baixo` |
| Sprint (velocidade extra) | `Shift` | `.` (ponto) |
| Chat de voz (*Push-to-Talk*) | `K` | — |
| Sair / Voltar | `Esc` | `Esc` |

## Estrutura principal

- [`Main/jogo.tscn`](Main/jogo.tscn) · [`Main/jogo.gd`](Main/jogo.gd) — cena principal da arena 3D, placar, menus e sincronização multiplayer
- [`Main/Player/`](Main/Player/) — raquetes ([`player.tscn`](Main/Player/player.tscn), [`player.gd`](Main/Player/player.gd), [`PlayerControl.gd`](Main/Player/PlayerControl.gd)) e bola ([`Bola.tscn`](Main/Player/Bola.tscn), [`Bola.gd`](Main/Player/Bola.gd))
- [`Main/Poderes/`](Main/Poderes/) — sistema de spawn e efeitos de poderes (`Acelerar`, `Lentidao`)
- [`Main/Login.gd`](Main/Login.gd) e [`Main/microphone.gd`](Main/microphone.gd) — conexão multiplayer e chat de voz
- [`resources/`](resources/) — imagens, músicas e efeitos sonoros

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/Pong3DMultiplayer.git
   ```
2. Abra o **Godot 4.8**, clique em **Importar** e selecione o arquivo [`project.godot`](project.godot).
3. Pressione `F5` para iniciar o jogo.
   - Para testar o **Multiplayer** na mesma máquina, abra duas instâncias do jogo (em **Depurar → Personalizar instâncias de execução...** no editor da Godot), crie a sala em uma e conecte na outra via `localhost`.

## Licença

Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
