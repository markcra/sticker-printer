# Sticker Printer

A one-page web app for printing labels and stickers on cheap Bluetooth mini thermal printers,
built for and tested on the **Cylo Mini Thermal Printer (B&M, model 436402)**, which shows up as
`CYLO BTPRINTER`. It replaces the WalkPrint app.

Open it in **Chrome or Edge** (Windows, Android, ChromeOS, macOS); it uses Web Bluetooth.
Firefox and iPhone Safari don't support Web Bluetooth.

## Features
- Text labels: 20 fonts, emoji, borders, white-on-black, date stamp, sideways banner mode
- Pictures: paste (Ctrl+V or the Paste button), auto-trim borders, dithering, zoom/crop with drag to move
- QR codes with a label
- Copies, auto-feed on/off (to nest designs tightly), Feed paper button

## Printer notes (Cylo / "BTPRINTER")
- BLE service `49535343-fe7d-4ae5-8fa9-9fafd205e455` (Microchip transparent UART);
  write to `…8841…`, notifications on `…1e4d…`
- Speaks ESC/POS: images via `GS v 0` raster, 384 dots wide (58 mm paper, 203 dpi)
- Ignores `ESC d` feed, so feeding is done with blank raster rows
- Flow control: notifies `err:` + `0x80` when its buffer is full, `err:` + `0x00` when ready
- Working settings: 180-byte chunks, 20 ms per chunk, 8 ms per dot row
