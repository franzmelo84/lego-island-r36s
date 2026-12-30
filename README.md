# LEGO Island — R36S Port

Ported by @franzmelo84

LEGO Island (1997) running natively on the R36S and RK3326 handhelds, built from the [isle-portable](https://github.com/isledecomp/isle-portable) decompilation project by isledecomp. No emulation: the original game code, recompiled for ARM64, rendering with SDL3/GLES at 640×480.

## Download

Get the latest release from the Releases page. The package contains no game data — bring your own copy.

## Requirements

- R36S or RK3326 handheld with PortMaster
- Your own copy of LEGO Island, version 1.1 in English (CD image)

## Installation

1. Download and extract the release zip into your `ports` folder.
2. Extract your LEGO Island CD image.
3. Copy the contents of the `Lego` folder from the disc into `ports/legoisland/LEGO/`.
4. Copy the contents of `DATA/disk/LEGO` from the disc into the same `LEGO` folder, merging both.
5. The result must look like this: `ports/legoisland/LEGO/data/` with the .DTA files and WORLD.WDB, and `ports/legoisland/LEGO/Scripts/` with the .SI files and subfolders.
6. Launch **LEGO Island** from your ports list.

## Controls

| Button | Action |
| :--- | :--- |
| D-Pad / Right stick | Move cursor |
| Left stick | Walk / scroll |
| A / R2 | Click / Accept |
| B / Select | Back |
| Start | Pause |
| Select + Start | Quit game |

## Credits

- Port: @franzmelo84
- Engine: [isledecomp/isle-portable](https://github.com/isledecomp/isle-portable)

## Português

Port do LEGO Island (1997) para o R36S e portáteis RK3326, compilado a partir do projeto de decompilação [isle-portable](https://github.com/isledecomp/isle-portable), do isledecomp. Sem emulação: o código original do jogo, recompilado para ARM64, com SDL3/GLES em 640×480.

### Download

Baixe a versão mais recente na página de Releases. O pacote não contém dados do jogo — traga sua própria cópia.

### Requisitos

- R36S ou portátil RK3326 com PortMaster
- Sua cópia do LEGO Island, versão 1.1 em inglês (imagem de CD)

### Instalação

1. Baixe e extraia o zip da release na sua pasta `ports`.
2. Extraia a imagem do seu CD do LEGO Island.
3. Copie o conteúdo da pasta `Lego` do disco para `ports/legoisland/LEGO/`.
4. Copie o conteúdo de `DATA/disk/LEGO` do disco para a mesma pasta `LEGO`, mesclando os dois.
5. O resultado precisa ficar assim: `ports/legoisland/LEGO/data/` com os arquivos .DTA e WORLD.WDB, e `ports/legoisland/LEGO/Scripts/` com os arquivos .SI e subpastas.
6. Abra **LEGO Island** na sua lista de ports.

### Controles

| Botão | Ação |
| :--- | :--- |
| D-Pad / Analógico direito | Move o cursor |
| Analógico esquerdo | Andar / rolar |
| A / R2 | Clique / Aceitar |
| B / Select | Voltar |
| Start | Pausa |
| Select + Start | Sair do jogo |

### Créditos

- Port: @franzmelo84
- Engine: [isledecomp/isle-portable](https://github.com/isledecomp/isle-portable)
