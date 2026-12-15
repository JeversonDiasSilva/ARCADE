# MiniOS Arcade — Manual

Console estilo **Batocera v44** sobre o **MiniOS 4.1.2 (Debian 12, XFCE)**: o PC liga direto no
EmulationStation (ES) do Batocera; os jogos rodam no RetroArch (cores libretro do Batocera v44) ou em
emuladores **standalone** (PlayStation 2, PSP, PS3, PS4, GameCube, Wii, Triforce, Wii U, 3DS, DS, N64,
Switch, Switch 2, Xbox, Xbox 360 e Android). Tudo é comandado pelo menu do ES, e os jogos abrem e fecham **direto na tela do jogo**,
sem mostrar janela de emulador.

Repositório dos releases: <https://github.com/JeversonDiasSilva/ARCADE>

---

## 1. Instalar

```sh
curl -fsSL https://github.com/JeversonDiasSilva/ARCADE/releases/latest/download/install.sh | bash
sudo reboot
```

O release tem **2 partes** (o GitHub aceita no máximo 2 GB por arquivo): `07-minios-arcade.sb` (o sistema)
e `08-minios-arcade-switch.sb` (Nintendo Switch e Switch 2). O instalador baixa as duas, confere o SHA-256,
copia para `/minios/modules/` da mídia do MiniOS e ajusta o boot (menu escondido, splash, sem texto).
Também grava **idioma pt_BR, fuso America/Sao_Paulo e teclado br/abnt2** no `minios.conf`
e dá o rótulo **ARCADE** ao disco. Já baixa também o **Wine completo** (~270 MB, ~2 GB instalado) para
`~/multi-jogos/sistema/wine`, para os jogos de Windows/MUGEN/IKEMEN abrirem direto. No primeiro login, `minios-arcade-user-setup` prepara o home.

Espaço livre: ~4,2 GB na mídia do MiniOS, ~2,5 GB para o Wine e, se for usar jogos de Android, 5 GB livres para o
preparo (ele ocupa 2,3 GB depois de pronto).
Para **atualizar**, rode o mesmo comando e reinicie: `~/multi-jogos` (jogos, saves, configurações) é mantido.
A instalação grava um registro em `/var/log/minios-arcade-install.log` (ver com `sudo`).

| opção (`bash -s -- ...`) | efeito |
| --- | --- |
| `--no-boot` | não mexe no bootloader |
| `--no-regional` | não troca idioma/fuso/teclado |
| `--file X.sb` | usa um módulo 07 já baixado (o 08 é procurado ao lado dele) |
| `--no-switch` | não instala o Switch (módulo 08) |
| `--no-wine` | não baixa o Wine na instalação (baixa no 1º jogo de Windows/MUGEN) |
| `--no-label` | não renomeia o disco (padrão: rótulo ARCADE) |
| `--remove` | apaga o módulo e restaura o boot original |

Conferir a versão instalada: `cat /usr/local/share/minios-arcade/VERSION`

### Attract-Mode Plus (opcional)
Outro frontend estilo fliperama, com os mesmos jogos, capas, saves e emuladores do ES, que continua sendo o
padrão. **Não vem na instalação.** Com o MiniOS Arcade já instalado, rode com o usuário normal (sem sudo):

```sh
curl -fsSL https://github.com/JeversonDiasSilva/ARCADE/releases/latest/download/install-attract.sh | bash
```

Abre em **Aplicativos → Jogos → Attract-Mode Plus** e fica todo em `~/multi-jogos/sistema/configs/attractplus`
(instruções no `LEIA.txt` de lá). Desinstalar: o mesmo comando, terminando em `| bash -s -- --remove`.

---

## 2. Pastas (tudo em `~/multi-jogos`, como o `/userdata` do Batocera)

Tudo do sistema multi-jogos fica numa pasta só, separada do resto do home (Desktop, Downloads…).
Para fazer backup ou levar para outro PC, basta copiar `~/multi-jogos`.

| pasta | conteúdo |
| --- | --- |
| `~/multi-jogos/roms/<sistema>/` | jogos — cada pasta tem um **`informações.txt`** com formatos aceitos, emulador e BIOS |
| `~/multi-jogos/bios/` | BIOS e firmwares (detalhes na seção 5) |
| `~/multi-jogos/saves/<sistema>/` | saves e save states |
| `~/multi-jogos/screenshots/` | capturas de tela |
| `~/multi-jogos/shaders/` | conjuntos de shaders do menu do ES |
| `~/multi-jogos/decorations/` | bezels (The Bezel Project) |
| `~/multi-jogos/music/` | músicas de fundo do ES |
| `~/multi-jogos/themes/` | temas do ES baixados |
| `~/multi-jogos/splash/` | vídeo de abertura próprio (o 1º `.mp4`/`.mkv`/`.webm` da pasta) |
| `~/multi-jogos/sistema/emulationstation/` | configurações do ES, controles (`es_input.cfg`), logs — **`~/.emulationstation` é um link para cá** |
| `~/multi-jogos/sistema/configs/retroarch/` | RetroArch (cores, shaders, perfis de controle — atualizáveis pelo Online Updater) |
| `~/multi-jogos/sistema/configs/{PCSX2,ppsspp,rpcs3,shadps4,evmapy}/` | emuladores standalone — **`~/.config/<emulador>` é um link para cá** |
| `~/multi-jogos/sistema/wine/custom/<runner>/` | runners do Wine: `wine-tkg` e `wine-proton` (baixados na instalação) e qualquer outro que você puser aqui |
| `~/multi-jogos/sistema/wine/{dxvk,mono,winetricks}` | DXVK/vkd3d-proton/nvapi/d7vk, wine-mono e winetricks |
| `~/multi-jogos/sistema/wine/{exe,msi,regs,fonts}/` | (opcional, como no Batocera) instaladores/registros/fontes aplicados no próximo jogo |
| `~/multi-jogos/sistema/wine-bottles/<sistema>/<runner>/` | prefixos ("garrafas") do Wine de cada jogo |

**Na rede (Samba):** `\\ARCADE` (ou `\\<IP do PC>`; no celular/Linux `smb://arcade`), usuário **arcade**,
senha **linux**. Cada pasta é um compartilhamento: `bios`, `roms`, `saves`, `cheats`, `decorations`, `music`,
`screenshots`, `shaders`, `splash`, `themes`, `sistema`. Trocar a senha: `sudo smbpasswd arcade`.

Instalações antigas (com `~/roms`, `~/bios`, `~/wine`… soltos no home) são **mudadas sozinhas** no
próximo login (`arcade-multi-jogos`): as pastas são movidas (nada é copiado nem apagado) e, se o mesmo
arquivo existir nos dois lugares, o antigo fica com o sufixo `.antigo-multi-jogos`. Registro em
`~/.cache/arcade-multi-jogos.log`.

---

## 3. Sistemas e emuladores

141 sistemas (catálogo do Batocera v44 + Switch, Switch 2, Xbox, Xbox 360 e Android). Os do PlayStation:

| sistema | pasta | emulador padrão (versão) | alternativas | formatos |
| --- | --- | --- | --- | --- |
| PlayStation | `psx` | RetroArch pcsx_rearmed | mednafen_psx, swanstation | .cue .chd .pbp .iso .m3u .img .mdf .toc .cbn .ccd |
| PlayStation 2 | `ps2` | **PCSX2 v2.8.2** (standalone) | RetroArch pcsx2, play | .iso .chd .cso .zso .bin .img .mdf .nrg .gz .dump .m3u |
| PSP | `psp` | **PPSSPP v2.0** (standalone) | RetroArch ppsspp | .iso .cso .pbp .chd .zip |
| PlayStation 3 | `ps3` | **RPCS3 v0.0.44-20769** (standalone) | — | .iso, pasta `.ps3`, `.psn` |
| PlayStation 4 | `ps4` | **shadPS4 v0.21.0** (standalone, com glibc 2.41 própria) | — | `.ps4` (formato do Batocera) |

Escolher outro emulador: no ES, **Opções do sistema** (ou do jogo) → **Emulador**.
As versões são fixadas no build (`tools/fetch-standalone.sh`, com SHA-256) — sempre a última
**estável** de cada projeto (o RPCS3 não tem "estável": usa-se o build oficial mais recente).

Os da Nintendo (standalone, sempre a versão mais nova de cada projeto):

| sistema | pasta | emulador padrão | alternativas | formatos |
| --- | --- | --- | --- | --- |
| GameCube | `gamecube` | **Dolphin** 2609-dev | — | .iso .rvz .gcm .gcz .ciso .wbfs .m3u .dol .elf |
| Wii | `wii` | **Dolphin** 2609-dev (controle vira Wiimote) | — | .iso .rvz .wbfs .gcz .ciso .wad |
| Triforce | `triforce` | **Dolphin** 2609-dev (com os ajustes de jogo do Batocera) | — | .iso .rvz |
| Wii U | `wiiu` | **Cemu** (compilado do código mais novo) | — | .wua .wud .wux .rpx .squashfs .wuhb |
| 3DS | `3ds` | **Azahar** 2127.1 | RetroArch | .3ds .cci .cia ... |
| DS | `nds` | RetroArch melonDS DS | **melonDS** 1.1 | .nds .zip ... |
| N64 | `n64` | **Mupen64Plus** (compilado; vídeo glide64mk2, GLideN64 ou rice) | RetroArch | .z64 .n64 .v64 .zip .7z (zip/7z são descompactados sozinhos) |
| Switch | `switch` | **Eden** | Suyu 0.0.4, Ryubing, Yuzu EA, Suyu 2024, Ryujinx, Ryujinx Avalonia, Ryujinx LDN, Sudachi | .nsp .xci .nsz .xcz .nro |
| Switch 2 | `switch2` | **Lichii** (Vulkan) | — | .nup .nsp .xci .nsz .xcz |

O Switch e o Switch 2 vêm dos pacotes JC GAMES para o Batocera v44
(<https://github.com/JeversonDiasSilva/switch-2025>), no módulo 08, **sem keys nem firmware**. Os
emuladores também ficam no menu **Aplicativos → Jogos** do XFCE (para configurar, instalar update/DLC).
O Ryujinx LDN é de 2023 e não roda vários jogos novos (use o Ryubing).

Os da Microsoft e o Android (todos nativos Linux, sem Wine):

| sistema | pasta | emulador padrão | alternativas | formatos |
| --- | --- | --- | --- | --- |
| Xbox | `xbox` | **xemu** 0.8.140 | — | .iso .xiso (formato XISO) |
| Xbox 360 | `xbox360` | **Xenia Edge** 20261213.2 (Vulkan) | Xenia Canary ff7fc3b | .iso .xex .zar, pasta `.xbox360` |
| Android | `android` | **Waydroid** 1.6.3 (Android 13) | — | .apk .xapk .apks .android |

**PlayStation 5:** não existe emulador de PS5 que rode jogos. Sites que oferecem um são golpe —
por isso não há sistema PS5.

### Formatos especiais
- **PS3**
  - `Jogo.iso` — imagem do Blu-ray (versões recentes do RPCS3);
  - `Jogo.ps3/` — **pasta** com `PS3_GAME/USRDIR/EBOOT.BIN`;
  - `Jogo.psn` — arquivo de texto com o ID de um jogo PSN já instalado no RPCS3 (ex.: `NPUB30910`).
- **PS4** (formato do Batocera): a pasta do jogo descompactada (`CUSAxxxxx`, com `eboot.bin`) dentro
  de `~/multi-jogos/roms/ps4` e, **dentro dela**, um arquivo vazio com o nome do jogo terminando em `.ps4`:
  `~/multi-jogos/roms/ps4/CUSA00001/Meu Jogo.ps4`. Também vale a própria pasta terminar em `.ps4`,
  ou um **squashfs** da pasta do jogo renomeado para `Meu Jogo.ps4`.
- **Xbox**: a imagem precisa estar no formato **XISO**. Uma ISO "redump" (cópia inteira do DVD) tem de ser
  convertida antes, por exemplo com `extract-xiso -r Jogo.iso`.
- **Xbox 360**
  - `Jogo.iso` — imagem do disco; `Jogo.zar` — arquivo do Xenia;
  - `Jogo.xex` — executável (jogo extraído / XBLA);
  - `Jogo.xbox360/` — **pasta** do jogo extraído (abre o `default.xex` de dentro).
- **Android**
  - `Jogo.apk` — o jogo; `Jogo.xapk` / `Jogo.apks` — jogo em várias partes. São instalados na 1ª vez que abrir;
  - `Jogo.android` — arquivo de texto só com o nome do pacote de um app já instalado (ex.: `com.empresa.jogo`).
- Um jogo de **PS1 colocado na pasta do PS2** é detectado (SYSTEM.CNF) e aparece um aviso para movê-lo
  para `~/multi-jogos/roms/psx` (o PCSX2 não roda PS1).

### Xbox e Xbox 360
- **Xbox:** precisa de dois arquivos do seu console (seção 5). O disco rígido virtual, vazio e formatado, é criado
  sozinho em `~/multi-jogos/saves/xbox/xbox_hdd.qcow2`, e **os saves ficam dentro dele**: inclua-o no backup.
- **Xbox 360:** não usa BIOS, mas exige uma placa de vídeo com **Vulkan 1.3**. Se um jogo não abrir no Xenia Edge,
  tente o **Xenia Canary** (opções do jogo → Emulador). Saves em `~/multi-jogos/saves/xbox360/<emulador>`; cada
  emulador tem os seus.
- **Opções no ES** (do sistema ou do jogo):

| opção | Xbox (xemu) | Xbox 360 (Xenia Edge e Canary) |
| --- | --- | --- |
| resolução interna | 1x (480p), 2x (960p), 3x (1440p) | 1x (720p), 2x (1440p), 3x (2160p) |
| proporção | automático, nativo do Xbox, 4:3, 16:9 | 16:9, 4:3 |
| encaixe na tela | manter a proporção, esticar, tamanho original | manter a proporção, esticar |
| outras | API gráfica (OpenGL ou Vulkan), memória (64 ou 128 MB) | upscale/nitidez (FSR, CAS), antisserrilhado (FXAA) |

### Android
- **Primeira vez:** ao abrir um jogo, o sistema baixa o Android (~1 GB, 2,3 GB no disco) e o tradutor para jogos
  feitos só para ARM. Precisa de internet e de 5 GB livres. Depois disso, o Android leva uns 15 s para iniciar a cada jogo.
- **Controle** (opções do jogo → CONTROLE):

| botão | modo **Toque na tela** (padrão) |
| --- | --- |
| direcional | deslizar o dedo |
| analógico esquerdo | mover o cursor |
| A | tocar (segure para manter o dedo na tela) |
| X | tocar no centro da tela |
| B | voltar |
| Start | Enter |
| Select + Start | sair do jogo |

  Para jogos que já aceitam controle, escolha **Nativo (gamepad)**.
- **Saves:** ficam dentro do Android, em `~/.local/share/waydroid`, **fora de `~/multi-jogos`**. Copiar só a pasta
  `multi-jogos` não leva os saves desses jogos.
- O Android vem sem a Play Store e sem os serviços do Google: jogos que dependem deles podem não funcionar.

### Windows, MUGEN e IKEMEN (padrão Batocera v44)

| sistema | pasta | emulador | formatos |
| --- | --- | --- | --- |
| Windows | `windows` | **Wine** — runner `wine-tkg` 11.17 (padrão) ou `wine-proton` 11.0-1 | `.pc` `.exe` `.wine` `.wsquashfs` `.wtgz` |
| Install a new Windows game | `windows_installers` | Wine (instala) | `.exe` `.msi` `.iso` |
| MUGEN | `mugen` | MUGEN pelo Wine (`wine-tkg`) | pasta `.pc` |
| IKEMEN | `ikemen` | **IKEMEN GO** commit 02a078d (o mesmo do Batocera v44) | pasta `.ikemen` ou `.pc` |

- **Wine:** as mesmas versões do Batocera v44 (wine-tkg 11.17, wine-proton 11.0-1, DXVK 3.1.1,
  vkd3d-proton 3.0.1, dxvk-nvapi 0.9.2, d7vk 2.2, wine-mono 11.3.0, winetricks 20260125), em builds
  **WoW64** do Kron4ek (rodam jogos de 32 e 64 bits sem bibliotecas de 32 bits no sistema).
  **Vêm na instalação:** o `install.sh` baixa tudo (wine-tkg + wine-proton, os dois wine-mono, DXVK…,
  ~270 MB, ~2 GB instalado) para `~/multi-jogos/sistema/wine`, com o SHA-256 conferido. Se na hora não
  houver internet/espaço (ou com `--no-wine`), a instalação segue e no primeiro jogo de Windows/MUGEN
  aparece "Baixando o Wine…" (reserva). Para baixar/conferir a qualquer hora: `arcade-wine install all`.
- **Outros runners:** qualquer pasta em `~/multi-jogos/sistema/wine/custom/` (ex.: um GE-Proton descompactado) aparece no ES
  em **opções do jogo → WINE RUNNER**, como no Batocera. As outras opções do Batocera também estão lá
  (DXVK, limite de FPS, mouse, desktop virtual, FSR, NVAPI…).
- **Jogo `.pc`:** a pasta do jogo (`~/multi-jogos/roms/windows/Meu Jogo.pc/`) com um `autorun.cmd`:
  `CMD="Jogo.exe"` (e, se o .exe estiver numa subpasta, `DIR=subpasta`). O prefixo fica em
  `~/multi-jogos/sistema/wine-bottles/windows/wine-tkg/Meu Jogo.pc.wine` e os saves que o `autorun.cmd` indicar
  (`SAVEDIR=`/`SAVEFILES=`) vão para `~/multi-jogos/saves/windows`.
- **Instalar:** coloque o instalador em `~/multi-jogos/roms/windows_installers` e abra pelo ES; o jogo instalado vira
  `~/multi-jogos/roms/windows/<data>_<nome>.wine` com o `autorun.cmd` criado sozinho (se achar um único .exe).
- **MUGEN:** `~/multi-jogos/roms/mugen/Meu Mugen.pc/` com `mugen.exe` e `data/mugen.cfg`. A cada jogo o `mugen.cfg`
  recebe tela cheia, resolução e teclas (igual ao `mugen.py` do Batocera). Sem `autorun.cmd`, abre o
  `mugen.exe`.
- **IKEMEN:** `~/multi-jogos/roms/ikemen/Meu Jogo.ikemen/` = a pasta do jogo (data/, chars/, stages/, font/…), sem
  precisar do executável. A config fica em `save/config.json` da pasta.
- **Controle no MUGEN/IKEMEN:** vira teclado (o "padtokeyboard"/evmapy do Batocera, com os mesmos
  `mugen.keys`/`ikemen.keys`): direcional = setas (jogador 2: W/A/S/D ou teclado numérico), botões =
  golpes, Start = Enter. Em jogos de Windows o controle vai direto para o jogo; para virar teclado, ponha
  `<jogo>.keys` (formato evmapy) ao lado do jogo ou em `~/.config/evmapy/<sistema>.keys`.
- **Sair:** Hotkey (Select) + Start — o Wine é fechado com calma (até 15 s) e a resolução volta.

### Desempenho
O arcade usa **zram** (swap comprimido em RAM, do tamanho da memória, zstd) e `vm.max_map_count` alto
(exigido pelos Ryujinx): Switch, Wii U e PS3 precisam de bastante memória — feche o Firefox antes de jogar.
Num PC de 8 GB com vídeo integrado, 2 GB ficam reservados para o vídeo (sobram ~5,7 GB).
PS3, PS4 e Xbox 360 exigem muito do PC. O Xbox 360 exige **Vulkan 1.3**, e o PS4 exige **AVX2 e Vulkan 1.3** (o instalador coloca o driver
Vulkan RADV da AMD). Num Ryzen 3 2200G (Vega 8) a maioria dos jogos de PS3/PS4 roda lenta ou não roda;
PS1, PS2 e PSP rodam bem.

---

## 4. Controles

Configure o controle no ES (**Configurações de controle → Configurar um controle**). O mapeamento do ES
vale em **todos** os emuladores (RetroArch, PCSX2, PPSSPP, RPCS3, shadPS4, xemu, Xenia…) — o launcher converte o
`es_input.cfg` (RetroArch: binds; standalone: `SDL_GAMECONTROLLERCONFIG`), por **posição** dos botões
(botão de baixo = Cross/B, direita = Circle/A, etc.).

Atalhos (segure **Select** = hotkey):

| Select + | RetroArch | PCSX2 | PPSSPP / RPCS3 / shadPS4 |
| --- | --- | --- | --- |
| **Start** | sair | sair | sair (vigia do controle) |
| B | menu | menu de pausa | — |
| A | reset | reset | — |
| X / Y | salvar / carregar estado | salvar / carregar | — |
| ↑ / ↓ | slot + / − | slot + / − | — |
| → | avanço rápido | turbo | — |

Xbox, Xbox 360 e Android: **Select + Start** sai do jogo. No Android os botões viram toques na tela (seção 3).

Teclado no PCSX2: Esc menu, F1 salvar, F3 carregar, F2 slot, Tab turbo, Alt+F4 sair.

---

## 5. BIOS e firmware

| sistema | o que colocar | onde |
| --- | --- | --- |
| PS1 | BIOS do PS1 (512 KB), **qualquer nome** | **qualquer pasta dentro de `~/multi-jogos/bios`** (ex. `~/multi-jogos/bios/psx`) — reconhecida pelo MD5 e ligada com o nome oficial (`scph5500/5501/5502/1001/101/7001...`) na raiz de `~/multi-jogos/bios` |
| PS2 | BIOS do PS2 (4 MB), ex. `scph77001.bin` | `~/multi-jogos/bios/ps2` (ou `~/multi-jogos/bios/pcsx2/bios`, `~/multi-jogos/bios`); com várias usa **US > EU > JP** (respeita a escolhida no PCSX2) |
| PS3 | firmware oficial `PS3UPDAT.PUP` (site da PlayStation) | qualquer pasta de `~/multi-jogos/bios` (ex. `~/multi-jogos/bios/ps3`) — **instalado sozinho** no RPCS3 na 1ª vez que abrir um jogo |
| PS4 | não precisa | — |
| Wii U | `keys.txt` (só para discos `.wud`/`.wux`) | `~/multi-jogos/bios/cemu/keys.txt` |
| DS | opcional: `bios7.bin`, `bios9.bin`, `firmware.bin` | raiz de `~/multi-jogos/bios` |
| Switch | `prod.keys`, `title.keys` + firmware (arquivos `.nca` extraídos) | `~/multi-jogos/bios/switch` e `~/multi-jogos/bios/switch/Firmware/` — todos os emuladores leem dali |
| Switch 2 | `prod.keys`, `title.keys` (com as chaves NX2) + firmware | `~/multi-jogos/bios/switch2` e `~/multi-jogos/bios/switch2/Firmware/` |
| PSP | não precisa | — |
| Xbox | do seu console: `mcpx_1.0.bin` (MCPX boot ROM) e `Complex_4627.bin` (BIOS) | `~/multi-jogos/bios` |
| Xbox 360 | não precisa | — |
| Android | não precisa (o Android é baixado na 1ª vez) | — |
| Outros | ver o `informações.txt` da pasta do sistema | raiz de `~/multi-jogos/bios` (o RetroArch usa `~/multi-jogos/bios` como pasta de sistema) |

---

## 6. Menu do EmulationStation

- **Sair → Reiniciar / Desligar:** reiniciam/desligam o PC de verdade (`systemctl reboot/poweroff`),
  tanto com o ES aberto no boot quanto aberto pelo XFCE.
- **Sair → Encerrar EmulationStation:** fecha só o ES e abre o desktop XFCE. Ao sair do XFCE volta o ES.
- **Configurações do sistema → Idioma, Layout/Variante do teclado, Fuso horário:** mostram o que está
  no **sistema**; mudar aqui muda o sistema (os dois `minios.conf`, `/etc/default/keyboard`,
  `/etc/timezone`, `/etc/default/locale`) e continua valendo depois de reiniciar.
  (Scripts: `batocera-keyboard`, `batocera-timezone`, `arcade-regional-sync`; o root é feito por
  `/usr/local/sbin/arcade-regional` via sudoers, que só aceita valores válidos.)
- **Configurações de jogo:** proporção, shaders, decorações (bezels), filtros, autosave etc. —
  aplicados pelo `/usr/local/bin/emulatorlauncher` (prioridade jogo > sistema > global).
- **Atualizações e downloads → The Bezel Project / Temas:** baixam bezels e temas.
- **Ctrl+Alt+T** (teclado): terminal com o Claude Code por cima do ES.

---

## 7. Problemas comuns

| sintoma | causa / solução |
| --- | --- |
| Tela preta no PS2 | jogo de PS1 na pasta do PS2 (agora aparece um aviso) ou BIOS ruim — veja `~/.config/PCSX2/logs/emulog.txt` |
| "BIOS não encontrada" no PS1 | BIOS com MD5 desconhecido (dump ruim) — veja `~/.emulationstation/emulatorlauncher.log` (linhas `BIOS:`) |
| PS3 pede firmware | falta `PS3UPDAT.PUP` em `~/multi-jogos/bios` |
| PS4 não abre | falta o `eboot.bin` na pasta do jogo (CUSAxxxxx) ou o arquivo `.ps4`; log em `~/.emulationstation/emulatorlauncher.log`. O shadPS4 exige glibc 2.38 e o Debian 12 tem 2.36: ele usa a glibc 2.41 do Debian 13 em `/usr/local/share/shadps4/glibc`, só para ele |
| Switch fecha sozinho depois de uns segundos | falta de memória (o sistema mata o emulador): feche o Firefox/outros programas |
| Switch sem controle | reconfigure o controle no ES; o launcher grava os botões no emulador a cada jogo |
| Switch 2 "Vulkan defeituoso" | não deve aparecer (o Lichii roda por um script próprio); se aparecer, veja `~/multi-jogos/sistema/logs/switch-launcher.log` |
| Xbox: "falta mcpx_1.0.bin / Complex_4627.bin" | copie os dois arquivos do seu Xbox para `~/multi-jogos/bios` |
| Xbox: o jogo não é reconhecido | a ISO não está no formato XISO: converta com `extract-xiso -r Jogo.iso` |
| Xbox 360 não abre o jogo | tente o Xenia Canary (opções do jogo → Emulador) e confira se a placa de vídeo tem Vulkan 1.3 (`vulkaninfo --summary`) |
| Android não abre na 1ª vez | falta internet ou espaço (5 GB livres) para preparar o Android; veja `~/.emulationstation/emulatorlauncher.log` |
| Android com tela preta depois de reiniciar o PC | corrigido na versão 2026.12.15: atualize pelo comando da seção 1 |
| O PC liga e pede usuário e senha | corrigido na versão 2026.12.15: atualize. Para entrar na hora: `arcade` / `linux` |
| Um emulador travou ao sair | depois do Hotkey+Start, o launcher fecha à força em até 5 s (RetroArch) e volta ao ES |
| Controle errado num jogo | reconfigure no ES e dê OK (vale na hora); log do launcher mostra `jogador N: ...` |
| ES fechou e abriu o desktop | foi escolhido "Encerrar EmulationStation"/"Área de trabalho"; log em `~/.emulationstation/session.log` |

Logs: `~/.emulationstation/{emulatorlauncher.log, session.log, es_log.txt}`.

---

## 8. Desenvolvimento (gerar um release)

Repo `~/minios-arcade` (branch `worktree-release-curl`).

```sh
bash tools/build-es.sh                       # recompila o ES (fonte ~/src/batocera-emulationstation + patches/es/*.patch)
python3 tools/gen-systems.py                 # es_systems.cfg, cores.tsv e os informações.txt
sudo tools/build-module.sh                   # dist/07-minios-arcade.sb (+ .sha256, VERSION); baixa os standalone
tools/make-installer.py --repo JeversonDiasSilva/ARCADE   # dist/install.sh
```

Switch (2ª parte do release): `sudo tools/build-switch-module.sh` → `dist/08-minios-arcade-switch.sb`
(baixa os pacotes do repositório switch-2025, sem keys/firmware; o make-installer exige o 08).
Cemu e Mupen64Plus: `tools/build-cemu.sh` (SÓ com 2 compilações em paralelo — com 4, um PC de 6 GB trava)
e `tools/build-mupen64plus.sh`.

Attract-Mode Plus (pacote opcional, fora dos módulos): `tools/build-attract-package.sh --repo JeversonDiasSilva/ARCADE`
→ `dist/attractplus-minios-arcade.tar.gz` (+ `.sha256`) e `dist/install-attract.sh`, publicados no mesmo release.

Publicar: subir `install.sh`, `07-minios-arcade.sb`, `08-minios-arcade-switch.sb`, os dois `.sha256` e
`VERSION` num release do GitHub marcado
como **latest** e **não pre-release** (pre-release quebra o link `latest`).
Antes de publicar, comparar o módulo novo com o instalado (`unsquashfs` + `diff -rq`).

Patches do ES (`patches/es/`): 0001 teclado virtual ABNT2, 0002 "Encerrar EmulationStation",
0003 instalador de temas, 0004 controles valem no OK, 0005 reiniciar/desligar via systemctl.
