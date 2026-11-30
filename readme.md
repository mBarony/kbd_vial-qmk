# Quantum Mechanical Keyboard Firmware

[![Current Version](https://img.shields.io/github/tag/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/tags)
[![Discord](https://img.shields.io/discord/440868230475677696.svg)](https://discord.gg/qmk)
[![Docs Status](https://img.shields.io/badge/docs-ready-orange.svg)](https://docs.qmk.fm)
[![GitHub contributors](https://img.shields.io/github/contributors/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/pulse/monthly)
[![GitHub forks](https://img.shields.io/github/forks/qmk/qmk_firmware.svg?style=social&label=Fork)](https://github.com/qmk/qmk_firmware/)

This is a keyboard firmware based on the [tmk\_keyboard firmware](https://github.com/tmk/tmk_keyboard) with some useful features for Atmel AVR and ARM controllers, and more specifically, the [OLKB product line](https://olkb.com), the [ErgoDox EZ](https://ergodox-ez.com) keyboard, and the Clueboard product line.

## Compilação do Hillside 46 (Vial)

Este repositório mantém só o teclado [Hillside 46](/keyboards/hillside/46/). Os layouts salvos do Vial ficam em [user_layout/](/user_layout/).

1. Instale o toolchain AVR e o gravador DFU (Arch Linux; em outras distribuições, veja o [guia de build do QMK](https://docs.qmk.fm/newbs_getting_started)):

       sudo pacman -S --needed base-devel git python avr-gcc avr-libc avr-binutils dfu-programmer

2. Na raiz do repositório, crie o ambiente Python e instale o QMK CLI:

       python -m venv .venv
       source .venv/bin/activate
       pip install qmk -r requirements.txt

3. Compile o firmware com o keymap do Vial. Na primeira vez, o `make` baixa os submódulos de `lib/`:

       make hillside/46/0_1:vial

   O arquivo gerado é `hillside_46_0_1_vial.hex`, na raiz do repositório.

4. Grave cada metade separadamente: conecte uma metade pelo USB, rode o comando abaixo e aperte o botão de reset da placa quando o terminal pedir. As duas metades usam o mesmo firmware, porque o lado é detectado pelo hardware.

       make hillside/46/0_1:vial:flash

5. Abra o [Vial](https://get.vial.today) e carregue um layout de `user_layout/` em *File > Load saved layout*.

## Documentation

* [See the official documentation on docs.qmk.fm](https://docs.qmk.fm)

The docs are powered by [VitePress](https://vitepress.dev/). They are also viewable offline; see [Previewing the Documentation](https://docs.qmk.fm/#/contributing?id=previewing-the-documentation) for more details.

You can request changes by making a fork and opening a [pull request](https://github.com/qmk/qmk_firmware/pulls).

## Supported Keyboards

* [Planck](/keyboards/planck/)
* [Preonic](/keyboards/preonic/)
* [ErgoDox EZ](/keyboards/ergodox_ez/)
* [Clueboard](/keyboards/clueboard/)
* [Cluepad](/keyboards/clueboard/17/)
* [Atreus](/keyboards/atreus/)

The project also includes community support for [lots of other keyboards](/keyboards/).

## Maintainers

QMK is developed and maintained by Jack Humbert of OLKB with contributions from the community, and of course, [Hasu](https://github.com/tmk). The OLKB product firmwares are maintained by [Jack Humbert](https://github.com/jackhumbert), the Ergodox EZ by [ZSA Technology Labs](https://github.com/zsa), the Clueboard by [Zach White](https://github.com/skullydazed), and the Atreus by [Phil Hagelberg](https://github.com/technomancy).

## Official Website

[qmk.fm](https://qmk.fm) is the official website of QMK, where you can find links to this page, the documentation, and the keyboards supported by QMK.
