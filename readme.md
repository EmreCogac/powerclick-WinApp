# PowerClick (Windows web version)

A Go app that turns your phone into a wireless left/right key remote for a Windows PC. This is the earlier, browser-based version of the desktop side; a native GUI version is in [fyne-PowerClick](https://github.com/EmreCogac/fyne-PowerClick). The phone side is [PowerClickAPP-MVVM](https://github.com/EmreCogac/PowerClickAPP-MVVM).

> **Important:** if you change the folder structure (`templates/`, `static/`), the application will not work properly.

## How it works

- Starts a Gin server on port 8080 and opens `http://localhost:8080/powerclick/app` in the browser.
- That page shows your PC's local IP address and a QR code for the phone app to connect.
- The phone calls the server, which presses the matching arrow key:

| Endpoint | Action |
| --- | --- |
| `GET /data/left` | presses the Left arrow key |
| `GET /data/right` | presses the Right arrow key |
| `GET /test` | returns a JSON health message |

## Run

```bash
go mod download
go run .
```

The phone and the PC must be on the same network. The server has no authentication, so only use it on networks you trust.

## Status

Beta, Windows only (it opens the browser with `cmd /c start`).
