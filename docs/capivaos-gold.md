# CapivaOS on the N4020 convertible

Field notes from the December 2026 GOLD installation, based on the CapivaOS microG 20261201-2051 image. The tablet boots Android from an external SSD through the Mint GRUB menu.

- **Touch and rotation.** The board-specific MSSL1680 firmware, Silead coordinate filter, its init service and the two Android input-device configuration files were carried forward with the kernel module supplied by this build. The owner confirmed usable touch and rotation.
- **Audio.** GOLD Audio v1.2 includes SOF card recovery and the amplifier workaround. Audio was stable on cold boot with the external SSD in the left USB port. The owner observed sound loss with the SSD in the right port. The electrical or driver cause is still unknown.
- **Video.** The local image removes the hardware VP9 decoder entry. Stripes also occurred with the PC AVC decoder. After testing the software video path with `persist.vendor.pc.hwvideo=0`, the owner reported working streaming TV and Kinopoisk. A deployment needs the persistent Android settings as well as the system image.
- **Convertible keyboard.** On this unit the built-in keyboard and touchpad already stop accepting input when folded. The keyboard's sysfs `inhibited` flag stayed at zero during the test. The screen KIOX020A and the base KIOX010A provided a usable hinge estimate after mapping the base axes to (Y, X, −Z). Three consecutive stable samples select tablet mode at 190° or above and laptop mode at 180° or below. Near the hinge axis, retain the previous mode.
- **Open issue.** For Android user 10, toggling `show_ime_with_hard_keyboard` through 0 → 1 → 0 changed LatinIME's `mIsInputViewShown` through false → true → false in Settings search. During an actual fold, the field sometimes reserved a blank keyboard area. A side rotation could also hide the keys. Acceptance requires typing on the visible keyboard after folding and resuming physical typing after unfolding.

The keyboard candidate still needs a hardware trial before it can be included in a deployment image.
