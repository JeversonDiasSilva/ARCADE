# 🎮 MiniOS ARCADE

**Transforma o PC numa máquina de fliperama com Linux.** Liga e já cai direto no EmulationStation,
no estilo Batocera — do Arcade aos consoles modernos, com a área de trabalho XFCE à mão quando precisar.

Feito sobre o **MiniOS 4.1 (Debian 12, XFCE)**.

## ⚡ Instalar

No MiniOS já instalado num pendrive/HD, abra o terminal e rode:

```sh
curl -fsSL bit.ly/MINIOS-ARCADE | bash
```

Depois é só reiniciar (`sudo reboot`): o PC liga direto no EmulationStation.

> O link curto leva ao instalador do último release:
> `https://github.com/JeversonDiasSilva/ARCADE/releases/latest/download/install.sh`

**Requisitos**
- MiniOS 4.1.x XFCE instalado em pendrive ou HD (mídia gravável — não funciona rodando da ISO/CD)
- Internet durante a instalação
- Espaço livre: ~4,2 GB na mídia do MiniOS (sistema + Switch) e ~2,5 GB para o Wine; mais 5 GB livres se for usar jogos de Android

## ✅ O que vem

- **Mais de 140 sistemas suportados**
  - **126 via RetroArch 1.22** (117 cores libretro, nos padrões do Batocera v44)
  - **21 com emuladores próprios:** PS2 (PCSX2), PS3 (RPCS3), PS4 (shadPS4), PSP (PPSSPP),
    Xbox (xemu), Xbox 360 (Xenia), Android (Waydroid), Switch e Switch 2,
    Wii U (Cemu), GameCube / Wii / Triforce (Dolphin), N64 (Mupen64Plus), Nintendo DS (melonDS), 3DS (Azahar), Windows (Wine), MUGEN e IKEMEN
- **EmulationStation do Batocera** com vídeo de abertura neon, temas e menu completo em português
- **Jogos de Windows direto do menu** — o Wine completo (wine-tkg + wine-proton, DXVK, mono…) já vem instalado
- **Jogos de Android direto do menu**, com controle: coloque os `.apk` ou `.xapk` em `~/multi-jogos/roms/android`.
  Na primeira vez que abrir um jogo, o sistema baixa o Android (~1 GB; precisa de 5 GB livres e ocupa 2,3 GB)
- **Xbox e Xbox 360 nativos**, com opções de tela e proporção no menu. O Xbox precisa da BIOS do seu console e de
  jogos em formato XISO; o Xbox 360 não usa BIOS, mas pede uma placa de vídeo com Vulkan 1.3
- **Hotkeys estilo Batocera** (Hotkey+Start sai do jogo, salvar/carregar estado…) e controles configurados
- **Boot limpo:** splash, sem texto na tela, menu de boot escondido (Esc mostra, com entrada de recuperação)
- **Área de trabalho XFCE** ao sair do ES — barra de tarefas discreta, sem notificações, tela sempre ligada
- **Pasta na rede (Samba):** `\\ARCADE` para copiar ROMs, BIOS e saves de outro computador
- Discos extras montados sozinhos no boot (ROMs e BIOS podem ficar em outro HD)

## 📁 Onde fica cada coisa

Tudo do arcade fica em **`~/multi-jogos`** (como o `/userdata` do Batocera):

| pasta | conteúdo |
| --- | --- |
| `~/multi-jogos/roms/<sistema>/` | seus jogos |
| `~/multi-jogos/bios/` | BIOS / firmwares (Switch: `bios/switch`, Switch 2: `bios/switch2`) |
| `~/multi-jogos/saves/` | saves e estados |
| `~/multi-jogos/sistema/` | configurações dos emuladores e o Wine |

Usuário **`arcade`**, senha **`linux`** (login automático). Sair do ES abre o XFCE; **Ctrl+Alt+T** abre um terminal.

## ⚙️ Opções do instalador

```sh
curl -fsSL bit.ly/MINIOS-ARCADE | bash -s -- --opção
```

| opção | efeito |
| --- | --- |
| `--no-switch` | não instala o Switch / Switch 2 |
| `--no-wine` | não baixa o Wine agora (baixa no 1º jogo de Windows/MUGEN) |
| `--no-regional` | não troca idioma/fuso/teclado (padrão: pt-BR, São Paulo, ABNT2) |
| `--no-label` | não renomeia o disco (padrão: rótulo ARCADE) |
| `--no-boot` | não mexe no menu de boot |
| `--remove` | desinstala e restaura o boot original (seus jogos em `~/multi-jogos` ficam) |

## 🕹️ Attract-Mode Plus (opcional)

Outro frontend estilo fliperama, com os mesmos jogos, capas, saves e emuladores do EmulationStation, que continua
sendo o padrão. **Não vem na instalação:** com o MiniOS Arcade já instalado, rode no terminal (sem sudo):

```sh
curl -fsSL https://github.com/JeversonDiasSilva/ARCADE/releases/latest/download/install-attract.sh | bash
```

Abre em **Jogos → Attract-Mode Plus**. Para desinstalar, use o mesmo comando com `bash -s -- --remove` no final.

## ⚠️ Aviso legal

O MiniOS ARCADE **não vem com jogos, BIOS, firmwares nem keys** e não ensina a baixar jogos piratas.
É para quem tem seus próprios consoles e jogos: extraia BIOS, firmwares, keys e dumps dos seus aparelhos e mídias.
Respeite os direitos autorais e apoie os desenvolvedores.

## 📖 Mais

- **Manual completo** (sistemas, BIOS, formatos, controles, Wine, problemas comuns): [docs/MANUAL.md](docs/MANUAL.md)
- Para desenvolver: o release tem 2 partes — `sudo tools/build-module.sh` (07, sistema),
  `sudo tools/build-switch-module.sh` (08, Switch) e `tools/make-installer.py --repo JeversonDiasSilva/ARCADE`
  (gera o `install.sh`). O Attract-Mode Plus é um pacote à parte: `tools/build-attract-package.sh --repo
  JeversonDiasSilva/ARCADE`. Detalhes no manual.
