.. _Recovery:

Enabling unified UBports recovery
=================================

Historicaslly each device port has vendored its own ~10 MiB copy of ``ramdisk-recovery.img`` but this shouldn't be required anymore after `unified UBports recovery <https://gitlab.com/ubports/porting/community-ports/halium-generic-adaptation-build-tools/-/merge_requests/70>` based on Halium 14 atm can be used across the board :)

Currently there are still quirks like broken FastbootD compared to Halium 11/12 recoveries and minimum LTS kernel requirement currently being v4.9 (leaving out some older Halium 9 ports) which has ``cgroup2`` support ``libprocessgroup`` currently seems keen to initialize and failure of which is deemed fatal.

Ideally, especially once the above are sorted out, enablement should be as simple as:

    deviceinfo_use_unified_recovery="true"
    deviceinfo_unified_recovery_ui_density="xxhdpi"

and just copying over ``ramdisk-recovery-overlay/system/etc/recovery.fstab`` from stock (vendor) ramdisk to further adapt for ``ext4`` userdata etc.

GKI v5.4/5.10 devices should disable ``CONFIG_USB_DUMMY_HCD`` in their kernels to avoid the need to configure ``sys.usb.controller`` prop in ``/init.recovery.*.rc`` for working USB, elsewhere this should be automatically working when the recovery boots.

Additional configuration
------------------------

Additional prop values should be added in ``ramdisk-recovery-overlay/prop.halium``, e.g. for tablets a horizontal UI may be interesting:

    ro.minui.default_rotation=ROTATION_RIGHT
    ro.minui.default_touch_rotation=ROTATION_RIGHT

Conditional or otherwise more advanced tweaks belong in ``ramdisk-recovery-overlay/init.recovery.${ro.hardware}.rc``.

Examples
--------

- `Volla Phone X, kernel v4.9, recovery partition, new integration <https://gitlab.com/ubports/porting/reference-device-ports/android10/volla-phone-x/volla-yggdrasilx/-/compare/focal..unified-recovery>`
- `Volla Phone Quintus, kernel v4.19, recovery as boot, switch from vendored copy <https://gitlab.com/ubports/porting/reference-device-ports/halium12/volla-x23/volla-vidofnir/-/compare/main..unified-recovery>`
- `Volla Phone X23, kernel v5.10, recovery as boot, switch from vendored copy <https://gitlab.com/ubports/porting/reference-device-ports/halium13/volla-phone-quintus/volla-algiz/-/compare/main..unified-recovery>`

As needed please :ref:`get in touch with the community for help. <Getting-community-help>`
