# Manhunt — Port for R36S (PortMaster / dArkOSRE)

[🇺🇸 English](#english) | [🇧🇷 Português](#português)

## 🇺🇸 English

A native ARM64 static recompilation and translation layer port of **Manhunt** (Original Xbox) built for handheld devices such as the **R36S** running **dArkOSRE** / **PortMaster**.

> **Disclaimer:** This project does **not** include any copyrighted game assets, executable code, or media files from Rockstar Games / Take-Two Interactive. You must provide your own legally obtained copy of the original Xbox game.

### Features

* **Native ARM64 Execution:** Static recompilation of the Original Xbox executable (`default.xbe`) running natively on `aarch64` Linux (`KMSDRM` / `SDL2`).
* **NV2A to OpenGL ES 3.2 Renderer:** Custom translation layer targeting the Mali-G31 GPU (`640x480`), featuring VAO state caching, persistent shader binary caching (`progcache.bin`), and off-screen render target scaling.
* **MCPX APU Audio Backend:** Standalone Xbox audio processing unit emulation outputting 48 kHz stereo PCM via SDL2/ALSA.
* **Automatic ISO Extraction:** Simply place your `.iso` file into `gamedata/` (with any filename) and launch the port—extraction happens automatically on first boot.
* **In-Game Quick Menu:** Integrated overlay menu allowing real-time adjustments (such as Draw Distance presets, camera axis inversion, and performance/visual tweaks) without restarting the game.
* **Native Gamepad Support:** Full XInput-to-SDL2 controller mapping preconfigured for the R36S.

### Requirements

* **Device:** R36S (or compatible RK3326 `aarch64` handheld with Mali-G31 GPU)
* **OS / CFW:** dArkOSRE / ArkOS with **PortMaster** installed
* **Game Image:** Original Xbox `.iso` of **Manhunt — Europe / PAL (Multi-5)**

### Installation

1. **Copy the Port Files:**
   Download or build the release package and place the `manhunt` folder and `Manhunt.sh` launch script into your PortMaster ports directory (typically `/roms/ports/` or `/roms2/ports/`).

2. **Add Your Original Game ISO (No Manual Extraction Needed):**
   Place your **Manhunt (Original Xbox — Europe / PAL Multi-5)** `.iso` file directly inside the `gamedata` folder. You can use **any filename** (e.g., `Manhunt.iso`), and the port will **automatically extract** the game files when you launch it:

   ```text
   /roms/ports/manhunt/
   ├── manhunt                  # Native ARM64 port binary
   ├── cache/                   # Persistent shader binary cache (auto-generated)
   ├── save/                    # Save data directory
   └── gamedata/                # <-- Drop your Xbox PAL Multi-5 .iso file here (any filename)
       └── Manhunt.iso
   ```

   > **Important:** Make sure you use the **Europe / PAL (Multi-5)** Xbox release, as memory layouts, XBE section offsets, and binary patches are specifically aligned to this version.

3. **Launch the Game:**
   Open **Ports** in EmulationStation on your R36S and select **Manhunt**. On first launch, wait for the automatic ISO extraction to complete.

### Controls & Quick Menu

| Action | R36S Button |
| :--- | :--- |
| **Move / Camera** | Left Analog / Right Analog |
| **Action / Stealth / Attack** | Face Buttons (`A`, `B`, `X`, `Y`) & Triggers (`L1`, `R1`, `L2`, `R2`) |
| **Pause / Map** | `START` / `SELECT` |
| **Quick Menu** | Accessible in-game via hotkey combination |
| **Exit to EmulationStation** | `SELECT + START` |

*Camera horizontal and vertical axis inversion can be toggled directly through the Quick Menu or in-game settings.*

### Performance & Caching Notes

* **First Boot / Level Loading:** On the first launch or when entering a new level for the first time, the renderer compiles OpenGL ES shaders and saves them to `/roms/ports/manhunt/cache/progcache.bin`. Subsequent boots and level loads reuse these cached binaries for faster startup and reduced gameplay stutter.
* **Target Hardware:** Tuned for the R36S Cortex-A35 (`1296 MHz`) and Mali-G31 GPU at `640x480` with a `30 FPS` frame-pacing cap.

### Support the Project & Sponsors

Porting classic games to native Linux ARM64 on low-power hardware like the R36S takes many hours of engineering, profiling, debugging, and optimization. All releases remain free and open-source, following a bring-your-own-files model with no paywalls.

If you enjoy this port and want to help sustain ongoing maintenance and fund new open-source ARM64 ports for the community, consider becoming a supporter on GitHub Sponsors:

* **GitHub Sponsors:** [https://github.com/sponsors/Blucasd735](https://github.com/sponsors/Blucasd735)

Your support directly helps cover development time, hardware testing, and new porting research.

### Legal Notice

All trademarks, game assets, audio, and original software belong to **Rockstar Games** and **Take-Two Interactive Software, Inc.** This repository contains only the compatibility/recompilation wrapper and build documentation.

---

## 🇧🇷 Português

Um port nativo em ARM64 baseado em recompilação estática e camada de tradução do **Manhunt** (Xbox Clássico), desenvolvido para consoles portáteis como o **R36S** rodando **dArkOSRE** / **PortMaster**.

> **Aviso Legal:** Este projeto **não** inclui nenhum arquivo protegido por direitos autorais, código executável original ou mídia da Rockstar Games / Take-Two Interactive. Você deve utilizar sua própria cópia legalmente obtida do jogo original de Xbox.

### Recursos

* **Execução Nativa em ARM64:** Recompilação estática do executável original do Xbox (`default.xbe`) rodando nativamente em Linux `aarch64` (`KMSDRM` / `SDL2`).
* **Renderizador NV2A para OpenGL ES 3.2:** Camada de tradução otimizada para a GPU Mali-G31 (`640x480`), com cache de estado VAO, cache persistente de shaders compilados (`progcache.bin`) e escalonamento de alvos *off-screen*.
* **Áudio MCPX APU:** Emulação independente da unidade de processamento de áudio do Xbox com saída PCM estéreo a 48 kHz via SDL2/ALSA.
* **Extração Automática da ISO:** Basta jogar o arquivo `.iso` dentro de `gamedata/` (com qualquer nome) e abrir o jogo — a extração é feita automaticamente na inicialização.
* **Quick Menu Integrado:** Menu rápido acessível durante o jogo para ajustes em tempo real (como predefinições de *Draw Distance*, inversão dos eixos da câmera e ajustes visuais/desempenho) sem precisar reiniciar.
* **Suporte Nativo a Controles:** Mapeamento completo de XInput para SDL2 pré-configurado para os botões do R36S.

### Requisitos

* **Console:** R36S (ou portátil compatível com chip RK3326 `aarch64` e GPU Mali-G31)
* **Sistema / CFW:** dArkOSRE / ArkOS com **PortMaster** instalado
* **Imagem do Jogo:** Arquivo `.iso` original de Xbox de **Manhunt — Europe / PAL (Multi-5)**

### Instalação

1. **Copie os Arquivos do Port:**
   Baixe ou compile o pacote de lançamento e coloque a pasta `manhunt` junto com o script `Manhunt.sh` no diretório de ports do PortMaster (geralmente `/roms/ports/` ou `/roms2/ports/`).

2. **Adicione o Arquivo `.iso` do Jogo (Sem Extração Manual):**
   Não é necessário extrair a imagem manualmente. Apenas copie o arquivo `.iso` do **Manhunt (Xbox Clássico — Europe / PAL Multi-5)** diretamente para dentro da pasta `gamedata` (pode ter **qualquer nome**, por exemplo `Manhunt.iso`). Ao executar o jogo, ele **extrairá automaticamente** os arquivos necessários:

   ```text
   /roms/ports/manhunt/
   ├── manhunt                  # Binário nativo ARM64 do port
   ├── cache/                   # Cache persistente de shaders (gerado automaticamente)
   ├── save/                    # Diretório de saves do jogo
   └── gamedata/                # <-- Jogue aqui o arquivo .iso Xbox PAL Multi-5 (com qualquer nome)
       └── Manhunt.iso
   ```

   > **Importante:** Certifique-se de usar a versão **Europe / PAL (Multi-5)** do Xbox, pois o mapeamento de memória, os offsets das seções do XBE e os patches binários são alinhados especificamente para essa edição.

3. **Inicie o Jogo:**
   Acesse a seção **Ports** no EmulationStation do seu R36S e selecione **Manhunt**. Na primeira execução, aguarde a extração automática da `.iso` concluir.

### Controles e Quick Menu

| Ação | Botão no R36S |
| :--- | :--- |
| **Mover / Câmera** | Analógico Esquerdo / Analógico Direito |
| **Ação / Furtividade / Ataque** | Botões de Face (`A`, `B`, `X`, `Y`) e Gatilhos (`L1`, `R1`, `L2`, `R2`) |
| **Pausa / Mapa** | `START` / `SELECT` |
| **Quick Menu** | Acessível no jogo via combinação de atalho |
| **Sair para o EmulationStation** | `SELECT + START` |

*A inversão dos eixos horizontal e vertical da câmera pode ser ativada diretamente pelo Quick Menu ou nas configurações do jogo.*

### Notas de Desempenho e Cache

* **Primeira Inicialização / Carregamento de Fases:** Na primeira execução ou ao entrar em uma fase pela primeira vez, o renderizador compila os shaders OpenGL ES e os salva em `/roms/ports/manhunt/cache/progcache.bin`. Nas execuções seguintes, esses binários são reaproveitados para acelerar o carregamento e reduzir engasgos durante o gameplay.
* **Hardware Alvo:** Ajustado para o processador Cortex-A35 (`1296 MHz`) e GPU Mali-G31 do R36S em `640x480` com limite de *frame pacing* em `30 FPS`.

### Apoie o Projeto e Sponsors

Portar jogos clássicos de forma nativa para Linux ARM64 em hardwares limitados como o R36S exige muitas horas de engenharia, análise de desempenho, depuração e otimização. Todos os *releases* permanecem gratuitos e de código aberto, no modelo em que o usuário fornece seus próprios arquivos, sem *paywalls*.

Se você curte este port e quer ajudar a manter as atualizações e viabilizar novos ports ARM64 *open-source* para a comunidade, considere apoiar pelo GitHub Sponsors:

* **GitHub Sponsors:** [https://github.com/sponsors/Blucasd735](https://github.com/sponsors/Blucasd735)

Seu apoio ajuda diretamente a custear o tempo de desenvolvimento, testes em hardware e pesquisa para novos ports.

### Aviso Legal

Todas as marcas registradas, ativos do jogo, áudios e software original pertencem à **Rockstar Games** e à **Take-Two Interactive Software, Inc.** Este repositório contém apenas a camada de compatibilidade/recompilação e a documentação de compilação.