# Hark Call — Installer / مثبّت هارك كول

**English.** Hark Call is a Windows app that answers and makes phone calls through a USB modem with an Arabic (Saudi) AI voice, and keeps customers, calls, appointments and messages in one dashboard. This repo only carries the installer and the update channel. Every installed copy checks here for new versions by itself and installs them only when the file matches its published SHA-256 fingerprint.

**عربي.** هارك كول برنامج ويندوز يرد ويتصل عن طريق مودم USB بصوت ذكي سعودي، ويجمع العملاء والمكالمات والمواعيد والرسائل في لوحة وحدة. هذا المستودع فيه المثبّت وقناة التحديث بس. كل نسخة مثبتة تتحقق من هنا بنفسها من الإصدارات الجديدة، وما تثبتها إلا إذا طابق الملف بصمته المنشورة (SHA-256).

## Install / التثبيت

Open **Windows PowerShell** and paste this one line / افتح **PowerShell** والصق هذا السطر:

```powershell
[Net.ServicePointManager]::SecurityProtocol='Tls12';$u='https://raw.githubusercontent.com/samie3/hark-call-install/main/install.ps1';iex((irm $u)-replace'^[^#]+')
```

Wait for "Hark Call vX.Y.Z is installed". Your data folder (customers, calls, recordings, keys, settings) is never touched by an install or update.
انتظر لين تطلع «Hark Call vX.Y.Z is installed». مجلد بياناتك (العملاء والمكالمات والتسجيلات والمفاتيح والإعدادات) ما يتغير أبداً مع التثبيت أو التحديث.

Or download and run / أو حمّل وشغّل:

```powershell
iwr https://github.com/samie3/hark-call-install/releases/latest/download/install.ps1 -OutFile "$env:TEMP\hark-call-install.ps1"; powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\hark-call-install.ps1"
```

## Files / الملفات

| File | What it is |
|---|---|
| `install.ps1` | The latest installer (also attached to the latest release) / آخر مثبّت |
| `install.ps1.sha256` | Its fingerprint: SHA-256 of `install.ps1` as UTF-8 text without the byte-order mark / البصمة |
| `latest.json` | Latest version, fingerprint and download links / آخر إصدار وروابطه |

Stable links / روابط ثابتة:
- https://github.com/samie3/hark-call-install/releases/latest/download/install.ps1
- https://github.com/samie3/hark-call-install/releases/latest/download/install.ps1.sha256
- https://raw.githubusercontent.com/samie3/hark-call-install/main/install.ps1

Changes in each version are listed in the release notes. / التغييرات لكل إصدار مكتوبة في ملاحظات الإصدار.
