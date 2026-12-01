# Solacta People — releases

Officiële Android-releases van Solacta People (APK). De broncode is privé.

## Installeren
Download de nieuwste `.apk` bij [Releases](../../releases/latest) en open hem op je telefoon.
Vanaf versie 1.0.7 meldt de app zelf wanneer er een update is.

## Controleren
Elke release vermeldt de SHA-256 van de APK. Alle versies zijn ondertekend met hetzelfde certificaat:

```
SHA-256: 0b9467bfb248cdb96e92c133052e09f5d09f37470d798bf6e942e48a420f80a2
```

Controleren met de Android build-tools: `apksigner verify --print-certs solacta-people-x.y.z.apk`.
Android installeert een update alleen als hij met dit certificaat is ondertekend.
