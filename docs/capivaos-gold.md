# CapivaOS on the N4020 convertible — GOLD RELEASE (2026-12-08)

Field notes from the December 2026 GOLD installation, based on the CapivaOS microG 20261201-2051 image. The tablet boots Android from an external SSD through the Mint GRUB menu.

- **Touch and rotation.** The board-specific MSSL1680 firmware, Silead coordinate filter, its init service and the two Android input-device configuration files were carried forward with the kernel module supplied by this build. The owner confirmed usable touch and rotation.
- **Audio.** GOLD Audio v1.2 includes SOF card recovery and the amplifier workaround. Audio was stable on cold boot with the external SSD in the left USB port. The owner observed sound loss with the SSD in the right port. The electrical or driver cause is still unknown.
- **Video.** The local image disables the hardware VP9 decoder entry with `enabled="false"` (the entry and binaries are retained). Stripes also occurred with the PC AVC decoder. After testing the software video path with `persist.vendor.pc.hwvideo=0`, the owner reported working streaming TV and Kinopoisk. A deployment needs the persistent Android settings as well as the system image.
- **Convertible keyboard.** On this unit the built-in keyboard and touchpad already stop accepting input when folded. The keyboard's sysfs `inhibited` flag stayed at zero during the test. The screen KIOX020A and the base KIOX010A provided a usable hinge estimate after mapping the base axes to (Y, X, −Z). Three consecutive stable samples select tablet mode at 190° or above and laptop mode at 180° or below. Near the hinge axis, retain the previous mode.
- **Earlier keyboard issue (resolved in the 8 December field test below).** For Android user 10, toggling `show_ime_with_hard_keyboard` through 0 → 1 → 0 changed LatinIME's `mIsInputViewShown` through false → true → false in Settings search. During an actual fold, the field sometimes reserved a blank keyboard area. A side rotation could also hide the keys. Acceptance requires typing on the visible keyboard after folding and resuming physical typing after unfolding.

The keyboard candidate subsequently passed the on-device trial and was integrated into the local GOLD image on 8 December 2026.

---

## GOLD RELEASE — 8 December 2026

**Status: owner-validated on the existing N4020 installation.** This is a
hardware field milestone, not a downloadable Android image or a claim that a
clean installation on another machine has been tested.

| Component | Validated configuration |
| --- | --- |
| System | CapivaOS Android 17 microG, lineage-pc-microg-20261201-2051 |
| Kernel | 7.2.15-lineage-pc |
| Storage | External ADATA SD620 512 GB SSD, **left USB port** |
| Touch | MSSL1680 firmware and native Silead unfold filter, Android init and IDC configuration |
| Rotation | Working in laptop and tablet orientations |
| Physical input | Built-in keyboard and touchpad switching confirmed by owner |
| Audio | GOLD Audio v1.2; system sounds, radio and YouTube working |
| Video | Software decoding via `persist.vendor.pc.hwvideo=0`; streaming TV, VK Video and Kinopoisk working |
| On-screen keyboard | GOLD Keyboard v1.0; LatinIME enabled on demand in tablet mode, suppressed in laptop mode |
| Final cold boot | Owner confirmed tablet, sideways orientation and laptop mode working |

The touch-coordinate correction method has now been reused across Linux,
FydeOS and native Android in the project. This is cross-platform reuse of
the method, not proof that the same executable, firmware or calibration is
suitable for arbitrary Silead hardware.

### Audio and video: preserve the known-good configuration

The owner traced the intermittent sound problem to changing the SSD from the
left USB port to the right port. Returning it to the left port restored sound
in all tested applications. The underlying electrical/driver mechanism is
unproven. Keep the left port for this baseline. The conditional SOF recovery
in v1.2 and the amplifier workaround remain installed; automatic recovery
from every possible failed boot has not been demonstrated.

The streaming comparison recorded PC AVC/H.264 at 852×480 with stripes and
a `CORRUPTED` configuration message, versus clean software AV1 at the same
resolution. Disabling only hardware VP9 did not fix live TV. The successful
broader workaround was:

```sh
setprop persist.vendor.pc.hwvideo 0
```

Applied on the device, followed by reboot. The owner confirmed streaming
and Kinopoisk playback. The presence of a Widevine APEX alone is not a DRM
certification or a guarantee for other services. Software decoding can
increase CPU load; no comprehensive thermal or high-resolution performance
benchmark has been recorded. Do not remove the existing working audio/touch
patches or re-enable hardware video just to reproduce the failure.

### GOLD Keyboard v1.0 — verified implementation

The stock `pc-tablet.sh` is a boot-time chassis-specific helper, not the
hinge controller needed here. In this build, no `SW_TABLET_MODE` event or
`pc_tablet_mode` setting was found; the physical input `inhibited` attributes
remained zero. Both Kionix IIO devices were readable. A separate keyboard-only
controller therefore uses their measured orientation, leaving rotation and
physical input handling alone.

The initial ADB pipeline tests were unreliable. Using `adb shell -n` for
nested calls prevented them from consuming the measurement stream. The corrected ADB test recorded 124.695 / 0, 363.754 / 1 and 127.563 / 0 (degrees / IME setting). The
subsequent fully on-device shell/awk test eliminated the pipeline dependency.

Autonomous test (8 December):

```text
ANGLE=129.394 IME=0
ANGLE=363.281 IME=1
ANGLE=129.619 IME=0
```

The owner confirmed the keyboard behavior, then confirmed laptop, tablet and
sideways rotation after installing the service and cold booting. No Debian
container or ADB session is required for the installed controller.

The installed script is `/system/etc/gold-keyboard.sh`. It discovers the
screen and base sensors by name rather than fixed IIO numbering, maps the
base axes to (Y, X, −Z), and computes the signed XZ angle. Three consecutive
one-second samples select tablet mode (at least 190°) or laptop mode (at
most 180°). Near vertical hinge-axis alignment, it holds the previous mode.
The near-zero angle wrap is specific to the measured convertible geometry;
it is not a universal hinge classifier. It modifies only Android user 10's
`show_ime_with_hard_keyboard` setting.

The static IME test for user 10 also confirmed the visible input view changing false → true → false when the setting changed 0 → 1 → 0. The final controller uses the built-in Android awk; Python is not needed.

The following is the deployed controller, transcribed from the successful
installation procedure (not an installer for other devices):

```sh
#!/system/bin/sh

export PATH=/system/bin:/vendor/bin
TAG=GOLD-KEYBOARD
S=
B=

for D in /sys/bus/iio/devices/iio:device*; do
    case "$(cat "$D/name" 2>/dev/null)" in
        i2c-KIOX020A:00) S="$D" ;;
        i2c-KIOX010A:00) B="$D" ;;
    esac
done

if [ -z "$S" ] || [ -z "$B" ]; then
    log -t "$TAG" "Kionix sensors not found"
    exit 1
fi

LAST=x
PREV=x
COUNT=0

log -t "$TAG" "GOLD Keyboard v1.0 started"

while true; do
    R=$(cat "$S"/in_accel_{x,y,z}_raw \
            "$B"/in_accel_{x,y,z}_raw 2>/dev/null |
        xargs | awk '
    NF==6 {
        if($1*$1+$3*$3<0.0625*($1*$1+$2*$2+$3*$3) ||
           $5*$5+$6*$6<0.0625*($4*$4+$5*$5+$6*$6))
            exit
        a=-atan2($5*$3+$6*$1,$5*$1-$6*$3)*57.29578
        if(a<30) a+=360
        if(a>=190) print a,1
        else if(a<=180) print a,0
    }')

    set -- $R
    if [ "$#" = 2 ]; then
        V=$2
        if [ "$V" = "$PREV" ]; then
            COUNT=$((COUNT+1))
        else
            COUNT=1
        fi
        PREV=$V
        if [ "$COUNT" -ge 3 ] && [ "$LAST" != "$V" ]; then
            settings --user 10 put secure \
                show_ime_with_hard_keyboard "$V" </dev/null
            ACTUAL=$(settings --user 10 get secure \
                show_ime_with_hard_keyboard </dev/null)
            if [ "$ACTUAL" = "$V" ]; then
                LAST=$V
                log -t "$TAG" "ANGLE=$1 IME=$ACTUAL"
            fi
        fi
    else
        COUNT=0
    fi
    sleep 1
done
```

The matching `/system/etc/init/gold-keyboard.rc`:

```text
service gold-keyboard /system/bin/sh /system/etc/gold-keyboard.sh
    class late_start
    user root
    group root
    seclabel u:r:su:s0
    disabled
    restart_period 10

on property:sys.boot_completed=1
    start gold-keyboard
```

The files are root-owned, with modes 0755 for the script and 0644 for the
init file. This service uses the privileged context available in the tested
permissive PC build; it is not suitable for arbitrary production Android
SELinux policies. The user ID must be verified before adapting it. The
controller is deliberately separate from the Silead filter and audio service.

Read-only checks after connecting ADB (select the actual device with `-s`
when more than one transport is listed):

```sh
adb shell getprop init.svc.gold-keyboard
adb shell logcat -d -s GOLD-KEYBOARD:V
adb shell settings --user 10 get secure show_ime_with_hard_keyboard
adb shell getprop persist.vendor.pc.hwvideo
```

### Local image provenance and rollback

The changes were made offline from Mint: copy the working ext4 system image,
edit the copy through a loop mount, check shell syntax, compare the protected
audio, touch and video files by SHA-256, unmount and run `e2fsck -fn`, verify
the original backup with `cmp`, and only then activate the new copy.
No kernel, GRUB or other OS partition changes were made for the keyboard.

| Local image | SHA-256 |
| --- | --- |
| Final GOLD `system.img` | `2b9f16b281ee0660dde949cf918e3642e47298b5c2ec8796c9efa66d842c7156` |
| `system.img.before-GOLD-keyboard` | `24e304d41b86afe487aaa56295e6c98a41fa276ffd360381e61d417c286270c3` |
| `system.img.before-GOLD-video` | `9f1ce70e0e6855a5434ebf3cd04b2cb029bae83642db5af42e1d2d8cc781ee60` |

These hashes identify local image files; the files themselves are not
published in this repository. For rollback, boot Mint rather than CapivaOS,
verify the correct partition and backup hash, and restore a **copy** of the
appropriate backup while preserving the original backup file. Do not apply
this procedure to an active Android image.

**Still outstanding:** make and verify a full offline CAPIVA partition backup
including persistent Android data/settings, especially the software-video
property. Restoring only the system image is not equivalent to restoring
the complete working system. No full-image restore trial, clean deployment
from this repository, or exhaustive long-term reliability test is claimed.
Keep personal data and full images out of this public repository.

Collaborative development: the device owner performed the hardware tests,
with two AI assistants helping with diagnostics and implementation.

## Краткий итог (RU)

8 декабря 2026 года владелец подтвердил финальный GOLD на Intel N4020:
звук, тачскрин Silead, автоповорот, потоковое видео и Кинопоиск,
переключение физических устройств и экранной клавиатуры в режимах
планшета/нетбука, в том числе при боковом повороте. Контроллер GOLD
Keyboard v1.0 работает через Android init без Debian и ADB. Внешний
ADATA SSD оставляем в левом USB-разъёме; причина зависимости звука от
разъёма не доказана. Видео — программное декодирование. Полный резервный
образ раздела с данными и настройками ещё предстоит сохранить.
