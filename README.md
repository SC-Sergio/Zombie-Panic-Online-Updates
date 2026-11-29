# Zombie Panic Online — actualizaciones

Este repositorio **solo distribuye** los instaladores del lanzador de *Zombie Panic Online* (proyecto cooperativo de
aficionados, 1–4 jugadores) y los **manifiestos firmados** que usa el botón **ACTUALIZACIONES** del lanzador.

- **No contiene código fuente**, ni la ROM, ni datos o gráficos del juego original, ni archivos privados.
- Necesitas tu propia copia legal del cartucho (SNES, USA); el programa la verifica por SHA-256 en tu PC.
- Cada versión está en [Releases](../../releases): `ZombiePanicOnline-<versión>-Setup.exe`, su `.sha256`
  y `zpo-update.json` (manifiesto firmado con Ed25519).
- El lanzador comprueba la firma con la clave pública incluida en el programa (también en
  [`keys/zpo-update-ed25519.pub`](keys/zpo-update-ed25519.pub)) y el SHA-256 del instalador antes de instalar nada.

## Instalar por primera vez
1. Descarga el último `ZombiePanicOnline-…-Setup.exe` de [Releases](../../releases/latest).
2. Ejecútalo (no necesita permisos de administrador). Windows puede avisar de que el editor es desconocido:
   «Más información» → «Ejecutar de todas formas».
3. A partir de ahí, el lanzador avisa solo de cada versión nueva: **ACTUALIZACIONES → ACTUALIZAR AHORA**.
   Tu ROM, controles, configuración y grabaciones se conservan.

## Verificar a mano (opcional)
PowerShell: `Get-FileHash .\ZombiePanicOnline-…-Setup.exe -Algorithm SHA256` y compáralo con el `.sha256` de la release.

Licencias de terceros incluidas en el instalador: LakeSnes (MIT), asar (LGPL, sin modificar), Pillow (HPND) — ver la
carpeta `licenses` del programa instalado.
