# GD PLAY Install

Downloads oficiais do **GD PLAY Desktop** (Windows / Linux).  
macOS (.dmg) é gerado automaticamente pelo CI e publicado nas [Releases](https://github.com/dvdbp206-hue/gdplay-install/releases).

## Downloads (v1.0.1)

Vá em **[Releases → v1.0.1](https://github.com/dvdbp206-hue/gdplay-install/releases/tag/v1.0.1)** e baixe:

| Arquivo | Plataforma | Notas |
|---------|------------|--------|
| `GDPLAY-*-windows-webview2-x64.zip` | Windows | Leve (~35 MB). Requer WebView2 do Windows. |
| `GDPLAY-*-windows-chromium-x64.zip` | Windows | Electron/Chromium (~110 MB zip). Extraia a pasta inteira. |
| `GDPLAY-*-linux-x86_64.AppImage` | Linux geral | `chmod +x` e execute. |
| `GDPLAY-*-linux-x64.tar.gz` | Linux | Extraia e rode o binário. |
| `GDPLAY-*-mac-*.dmg` / `.zip` | macOS | Publicado pelo CI quando o build terminar. |

## Windows rápido

1. Baixe o zip WebView2 **ou** Chromium  
2. Extraia  
3. Execute `Player.exe` (WebView2) ou `GD PLAY.exe` (Chromium)

## Linux rápido

```bash
chmod +x GDPLAY-*-linux-x86_64.AppImage
./GDPLAY-*-linux-x86_64.AppImage
```

## Código-fonte (privado)

Build / CI: [dvdbp206-hue/gdplay-desktop](https://github.com/dvdbp206-hue/gdplay-desktop)

## Aviso

Este software é apenas um shell para abrir o WebPlayer. Não vende conteúdo IPTV.
