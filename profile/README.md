# audit-kit

Herramientas para **inspeccionar equipos durante el mantenimiento preventivo** sin instalar nada y **sin
memoria USB** (así no se lleva un virus de un equipo a otro): cada herramienta se descarga en el momento
desde GitHub y deja un reporte **HTML** para leer y un **JSON** para el inventario.

## Inicio rápido

**Windows** (PowerShell):

```powershell
irm xeland314.github.io/win | iex
```

**Linux** (terminal):

```bash
curl -fsSL xeland314.github.io/linux | bash
```

Los dos abren un menú. Para ejecutar una opción directo, con argumentos para la herramienta:

```powershell
& ([scriptblock]::Create((irm xeland314.github.io/win))) -Opcion 5 -NoOpen
```

```bash
curl -fsSL xeland314.github.io/linux | bash -s -- --opcion 1 --no-abrir
```

## Repositorios

| Repo | Qué inspecciona | Windows | Linux |
|---|---|---|---|
| [WindowsDiagnosis](https://github.com/xeland314/WindowsDiagnosis) | PC o laptop con Windows y lo conectado: monitores, impresoras, UPS USB, periféricos. Además salud, autoarranque, LOPDP y Windows 11 | `Inspeccion-Mantenimiento.ps1` (opción 5) | — |
| [LinuxDiagnosis](https://github.com/xeland314/LinuxDiagnosis) | PC, laptop o servidor con Linux | — | `inspeccion.sh` (opción 1) |
| [NetworkDiagnosis](https://github.com/xeland314/NetworkDiagnosis) | Router, switches, access points, impresoras de red (SNMP), cámaras y grabadores, internet | `Red.ps1` (opción 6) | `red.py` (opción 2) |
| [AndroidDiagnosis](https://github.com/xeland314/AndroidDiagnosis) | Tabletas y celulares Android por cable (adb) | `Android.ps1` (opción 7) | `android.sh` (opción 3) |

Todas siguen el mismo [esquema de indicadores](../ESQUEMA.md): cada indicador tiene un valor medido, un
umbral, un estado (`ok`, `alerta`, `critico`, `no_verificado`, `no_aplica`) y la acción que corresponde.
Lo que no se puede medir por software nunca sale como `ok`: sale `no_verificado` con la forma de revisarlo
a mano. Lo visual y táctil del Nivel 1 (polvo, cables pelados, óxido, batería hinchada) se sigue
revisando en persona.

## Seguridad

- Nada se instala. Los scripts quedan en la carpeta temporal (`%TEMP%\audit-kit` o `/tmp/audit-kit`) y se
  pueden revisar antes de ejecutarlos.
- Con antivirus estricto, descarga primero y ejecuta después (los README de cada repo lo explican).
- NetworkDiagnosis solo lee lo que los equipos publican: no prueba claves. Úsalo en redes que administras.
- Los reportes contienen datos del equipo (nombre, serie, IP, MAC): guárdalos en un lugar controlado.
