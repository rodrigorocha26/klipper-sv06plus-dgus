# Klipper com Tela LCD Original — Sovol SV06 Plus

Fork do Klipper que mantém suporte à **tela LCD original (DWIN T5UID1)** da Sovol SV06 Plus, compatível com **Klipper v0.13+**, **Python 3.12** e **Ubuntu 24.04**. Atualiza automaticamente toda semana com o Klipper master.

> Baseado no trabalho de [gbkwiatt](https://github.com/gbkwiatt/klipper) e [fryc88](https://github.com/fryc88/klipper-sv06plus-screen).

---

## O que este fork resolve

O Klipper oficial não suporta a tela DWIN T5UID1 da SV06 Plus. Os branches que adicionavam esse suporte (Desuuuu/klipper, gbkwiatt/klipper) são baseados no Klipper v0.11 e têm dois problemas críticos com as versões atuais do sistema:

- **Erro Python 3.12:** `RawConfigParser has no attribute 'readfp'`
- **Erro de linker com GCC 13:** `undefined reference to '__exidx_start'`

Este fork corrige os dois problemas e mantém sincronização semanal automática com o Klipper master.

---

## Requisitos

- Sovol SV06 Plus com Klipper já instalado
- Host rodando Ubuntu 22.04 ou 24.04 (ou Raspberry Pi OS)
- Python 3.10+ 
- Cartão microSD até 8GB, FAT32
- Chave allen 2.5mm (para abrir a tela)
- GCC ARM 10.3 (instruções abaixo)

---

## Parte 1 — Flashar a tela LCD (físico)

> Se sua tela já foi flashada com o firmware DWIN do fryc88, pule para a Parte 2.

1. Baixa o firmware da tela em: https://github.com/fryc88/klipper-sv06plus-screen
2. Clica em **Code → Download ZIP** e extrai
3. Copia a pasta `DWIN_SET` para a raiz de um cartão microSD — deve ser a **única pasta** no cartão
4. Desliga a impressora
5. Remove a tela (cabo + 4 parafusos allen na traseira)
6. Solta os 3 clipes plásticos e abre a tampa traseira da tela
7. Insere o microSD no leitor interno da tela
8. Reconecta a tela e liga a impressora
9. Aguarda — vai aparecer uma tela azul com arquivos sendo gravados
10. Quando aparecer `Flash CRC32 check: 000` está pronto
11. Desliga, remove o cartão, fecha a tela e recoloca na impressora

---

## Parte 2 — Instalar o GCC ARM 10.3

O GCC 13 (padrão no Ubuntu 24.04) tem incompatibilidade de linker com este branch. Instala o GCC 10.3 manualmente:

```bash
cd ~
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2
tar xjf gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2
```

---

## Parte 3 — Trocar o branch do Klipper

Faz backup do config primeiro:

```bash
cp ~/printer_data/config/printer.cfg ~/printer.cfg.bak
```

Adiciona este repositório como remote e troca o branch:

```bash
cd ~/klipper
git remote add sv06plus https://github.com/rodrigorocha26/klipper-sv06plus-dgus.git
git fetch sv06plus
git checkout sv06plus/dgus-sv06plus-updated -b dgus-sv06plus-updated
```

---

## Parte 4 — Compilar o firmware

```bash
cd ~/klipper
make menuconfig
```

Seleciona as seguintes opções:
- **Micro-controller Architecture:** STMicroelectronics STM32
- **Processor model:** STM32F103
- **Enable extra low-level configuration options:** marcado
- **Disable SWD at startup (for GigaDevice stm32f103 clones):** marcado
- **Bootloader offset:** 28KiB bootloader
- **Clock Reference:** 8 MHz crystal
- **Communication interface:** Serial (on USART1 PA10/PA9)
- **Enable DGUS T5UID1 screen:** marcado
- **Screen serial interface:** USART3 (on PB11/PB10)
- **Baud rate:** 250000

Salva e compila:

```bash
make clean
PATH=~/gcc-arm-none-eabi-10.3-2021.10/bin:$PATH make -j4
```

---

## Parte 5 — Flashar a placa da impressora

```bash
sudo mount /dev/sdb1 /mnt/sdcard   # ajuste o device conforme seu sistema
sudo cp ~/klipper/out/klipper.bin /mnt/sdcard/firmware.bin
sudo umount /mnt/sdcard
```

1. Remove o cartão do computador
2. Desliga a impressora
3. Insere o cartão no slot da **placa mãe** da impressora
4. Liga a impressora e aguarda 30 segundos
5. Desliga, remove o cartão e liga novamente

> **Importante:** Use sempre um nome de arquivo diferente do último flash (firmware.bin, firmware2.bin, etc.) para forçar o reflash.

---

## Parte 6 — Configurar o printer.cfg

Adiciona a seção da tela no `printer.cfg`, logo após o `[exclude_object]`:

```ini
[t5uid1]
firmware: dgus_reloaded
update_interval: 1
machine_name: Sovol SV06 Plus
volume: 75
brightness: 80
```

Reinicia o Klipper:

```bash
sudo systemctl restart klipper
```

---

## Parte 7 — Configurar o Moonraker para atualizações

Adiciona no `moonraker.conf`:

```ini
[update_manager klipper]
type: git_repo
path: ~/klipper
origin: https://github.com/rodrigorocha26/klipper-sv06plus-dgus.git
primary_branch: dgus-sv06plus-updated
env: ~/klippy-env/bin/python
requirements: scripts/klippy-requirements.txt
install_script: scripts/install-octopi.sh
```

Configura o tracking do branch:

```bash
cd ~/klipper
git branch --set-upstream-to=sv06plus/dgus-sv06plus-updated dgus-sv06plus-updated
sudo systemctl restart moonraker
```

---

## Funcionalidades da tela LCD

Com o firmware instalado, a tela oferece:

- Home de todos os eixos ou individual
- Controle de temperatura do bico e mesa em tempo real
- Controle da velocidade do fan
- Progresso da impressão em %
- Mover X, Y, Z manualmente
- Babystep Z (ajuste fino do Z offset durante a impressão)
- Perfis de pré-aquecimento (PLA, PETG, ABS)
- Pausar e cancelar impressão

---

## Atualizações automáticas

Este fork sincroniza automaticamente com o Klipper master toda segunda-feira às 6h via GitHub Actions. Se houver conflitos no merge, o workflow falha e você recebe notificação por email — nesse caso é necessário resolver manualmente.

Para atualizar o Klipper no host após o fork ser atualizado, use o Update Manager do Mainsail normalmente.

Após cada atualização do Klipper, recompile e reflashe a placa:

```bash
cd ~/klipper
make clean
PATH=~/gcc-arm-none-eabi-10.3-2021.10/bin:$PATH make -j4
# Copie klipper.bin para o SD e reflashe a placa
```

---

## Solução de problemas

**`RawConfigParser has no attribute 'readfp'`**
Este erro já está corrigido neste fork. Se aparecer, verifique se está no branch correto:
```bash
cd ~/klipper && git branch
```

**`pin PA2 is reserved for t5uid1`**
A Screen serial interface está configurada como USART2 — troque para USART3 no menuconfig e recompile.

**`MCU Protocol error`**
A placa precisa ser reflashada com o novo klipper.bin.

**`Unknown command: t5uid1_ping`**
A placa ainda tem o firmware antigo. Recompile e reflashe.

**Tela mostrando só o logo do Klipper**
Normal até o firmware ser flashado na placa e o `[t5uid1]` ser adicionado ao printer.cfg.

---

## Créditos

- [Klipper3D](https://github.com/Klipper3d/klipper) — firmware original
- [Desuuuu](https://github.com/Desuuuu/klipper) — suporte DGUS original
- [gbkwiatt](https://github.com/gbkwiatt/klipper) — branch dgus-reloaded atualizado
- [fryc88](https://github.com/fryc88/klipper-sv06plus-screen) — firmware da tela para SV06 Plus

---

## Licença

GPL-3.0 — mesma licença do Klipper original.
