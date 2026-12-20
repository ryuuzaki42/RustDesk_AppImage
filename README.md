
# RustDesk_AppImage

An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer/Anydesk

https://rustdesk.com/

## Repository: https://github.com/ryuuzaki42/RustDesk_AppImage
    RustDesk: 1.5.5

### Why a new version, if the official repository already provides an AppImage?
- The official AppImage does not display the graphical interface on Slackware, so made this version using the official AppImage
- https://github.com/rustdesk/rustdesk/issues/10490 and https://github.com/rustdesk/rustdesk/discussions/10492
- Removed `libdrm.so.2*` in `usr/lib/x86_64-linux-gnu/` from the AppImage and rebuilt

---
https://github.com/rustdesk/rustdesk/releases/latest
