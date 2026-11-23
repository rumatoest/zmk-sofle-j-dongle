# Better config for Sofle-J ZMK Dongle from PandaKB

I do respect the quality of a hardware builds from [Panda KB](https://pandakb.com)
but I have to say that their keyboard layout sucks.

This is an attempt to make a layout that will not mess with your muscle memory to much.
I hope it will make switching between split/regular keyboards much easier.

## Understanding layout

Most keys are located on the similar positions as on a regular keyboard.
But it is not always usefull thus I duplicates some of them on additional layers.

I'm still working on this layout. It has many empty spots for the left hand. This is where you can customize it.

### Base layer

At least one keys column is missed on the right half.
So puting all keys at their regular places is not possible.

**Enter** & **Backspace** were moved to different place.
But still **backspace** could be pressed with an index finger.

**Esc** placed on an extremely rarely used **CapsLock** position so it would not harm your typing.

It looks like **Alt** and **Ctrl** are swapped but they are not.
**Alt** is almost on it's regular position related to the letters (somewhere under X-Z and &lt;-&gt;).
Having **Ctrl** in this area is not a big dial considering that your thumbs should work with 6 more different keys instead of single a space bar.

Maybe right Alt could be replaced with something else but I will leave it symmetrical for now.

### Layer 1

This one contains missing keys from a base layer and arrow keys.

Enter & Esc are located in familiar places with CapsLock as well.

Delete is present on this layer with an another Backspace.

Left half is almost empty for now.

### Layer 2

This is mostly for your Fn buttons, NumPad and braces.
Some num pad keys are rearranged to fit less rows.

Pressing "_","+","{","}","&lt;","&gt;" without Shift is more comfortable.

Esc, Enter & CapsLock are still on familiar places.

### Mouse layer

Controlling mouse from keyboard is kinda cool.
You can get use to it and may not touch your mouse most of the time.

### Configuration layer

This is and odd type of layer with only keyboard specific configs and symmetric buttons for a system actions: soft off, reset, bootloader.

Cfg layer is togglable from both halves (by pressing two keys around layer key while holding the latter).
**And there is a reason for that** in a case if half of keyboard lost connection or lagging you can toggle it to cfg layer and reset.

![KB Layour](keymap-drawer/eyelash_sofle.svg)

