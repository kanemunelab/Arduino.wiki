# What we need to make a branch to Arduino?

We are researchers on educational programming languages, and we have our original one, the name is "[Dolittle](http://dolittle.eplang.jp/)".

In order to support Arduino with Dolittle, we currently embed Arduino programming environment which composed of Wiring and other Arduino libraries, avr-gcc compilers, and avrdude.

We currently make a support for "Studuino" Arduino (Pro Atmega168 8MHz) compatible board with Toshiba TB6552 motor driver IC by [Artec co. ltd.](http://www.artec-kk.co.jp/studuino/Studuino_dl.html).  This board is an unofficial 3rd party board for Arduino team.

That's why we need to show what we made our modification with the branch to original open source Arduino IDE repository.

## Current Status

Added a definition on "Studuino" board configuration to "hardware/arduino/avr/boards.txt".

Please review a history with: https://github.com/kanemunelab/Arduino/commit/0e2f724f38c39bb1c4e366dd5a9b3758c3553f62