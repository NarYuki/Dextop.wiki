# Compatibility

## Samsung DeX

Fully supported on devices running One UI 8 or later and currently the most complete environment. Devices running earlier One UI releases are likely to be incompatible because older DeX implementations may not provide the display and window-management behavior required by Dextop. Dextop treats DeX as platform-managed and avoids applying generic freeform settings that could conflict with Samsung's desktop implementation.

## Google Pixel

Limited and incomplete. Behavior depends on the Android release, freeform/desktop implementation, and hidden API availability.

## OPPO ColorOS

Limited and incomplete. ColorOS can display the desktop, but platform components such as the taskbar may not appear.

## Xiaomi MIUI and HyperOS

Not supported. The desktop environment is disabled on Xiaomi devices running MIUI or HyperOS.

## Other devices

Experimental. Dextop has profiles for major OEM families, but a vendor profile does not guarantee that every model or firmware implements the required services.

## Android version

Android 10 or later is the minimum requirement. Most devices require Android 14 or later for a usable desktop environment.

At runtime Dextop probes APIs and tries ordered mirror and windowing strategies. A model-specific workaround must be isolated by manufacturer, model, codename, fingerprint prefix, and SDK range.

See [Adding device support](https://github.com/NarYuki/Dextop/blob/main/docs/ADDING_DEVICE_SUPPORT.en.md) for implementation and validation requirements.

## Reporting another device

Use **Settings → Device report** to prepare a structured compatibility report by email. See [Device reports](Device-Reports) for the complete procedure and collected fields. You may additionally attach **Settings → App information → Operation log and device diagnostics** to a [device support issue](https://github.com/NarYuki/Dextop/issues/new?template=device_support.yml) when detailed troubleshooting logs are needed.
