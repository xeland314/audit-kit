# Esquema común de inspección

Todos los paquetes del kit (WindowsDiagnosis, LinuxDiagnosis, NetworkDiagnosis, AndroidDiagnosis)
generan **dos salidas con el mismo contenido**:

- `Inspeccion_<equipo>_<aaaammdd-hhmm>.json` — para el inventario u otra herramienta.
- `Inspeccion_<equipo>_<aaaammdd-hhmm>.html` — portable, CSS inline, sin JS ni CDN, imprimible.

Los indicadores siguen los criterios del cronograma de mantenimiento preventivo: cada uno tiene
un **valor medido**, un **umbral** y la **acción** que corresponde si se cumple.

## JSON

```json
{
  "esquema": "audit-kit/inspeccion@1",
  "herramienta": "WindowsDiagnosis/Inspeccion-Mantenimiento",
  "version": "1.0.0",
  "fecha": "2026-12-17T10:30:00-05:00",
  "nivel": "N2",
  "equipo": {
    "tipo": "escritorio",
    "nombre": "PC-RECEPCION",
    "fabricante": "Dell Inc.",
    "modelo": "OptiPlex 7050",
    "serie": "ABC1234",
    "so": "Windows 11 Pro 23H2",
    "direccion": "192.168.1.20",
    "mac": "AA:BB:CC:DD:EE:FF"
  },
  "indicadores": [
    {
      "actividad": "Evaluación del estado de discos duros y SSD",
      "indicador": "Espacio libre en C:",
      "valor": 9.5,
      "unidad": "%",
      "umbral": "< 15 %",
      "estado": "alerta",
      "accion": "Liberar espacio",
      "detalle": "22.1 GB libres de 232.9 GB"
    }
  ],
  "resumen": { "ok": 14, "alerta": 2, "critico": 0, "no_verificado": 3, "no_aplica": 1 }
}
```

- `equipo.tipo`: `escritorio`, `laptop`, `impresora`, `periferico`, `tableta`, `celular`, `camara`,
  `grabador`, `ups`, `monitor`, `router`, `switch`, `access_point`, `servidor`, `internet`, `otro`.
- `equipo` puede llevar campos extra para el inventario: `cpu`, `ram_gb`, `discos`, `puerto`,
  `servidor_web`. Quien lea el JSON debe ignorar los que no conozca.
- Inspección de un equipo (WindowsDiagnosis, LinuxDiagnosis): `equipo`, `indicadores` y `resumen` en
  la raíz, más `equipos_conectados` (monitores, impresoras, UPS, periféricos) con la forma de abajo.
- Inspección de varios equipos (NetworkDiagnosis, AndroidDiagnosis): la raíz lleva
  `"equipos": [ { "equipo": {...}, "indicadores": [...], "resumen": {...} } ]` y un `resumen` total.
- `estado`:
  - `ok` — dentro del umbral.
  - `alerta` — se cumple el umbral: hacer la acción en esta visita o en la siguiente.
  - `critico` — riesgo de pérdida de datos o de daño: acción inmediata o correctivo (F3).
  - `no_verificado` — no se pudo medir por software (falta permiso, sensor o herramienta). Nunca
    se reporta como `ok`. El `detalle` dice cómo revisarlo a mano.
  - `no_aplica` — el indicador no corresponde a este equipo.
- `valor` es número cuando se puede; si no, texto. `unidad` puede ir vacía.
- Textos en español, sin datos personales innecesarios (no nombres de usuario salvo que se pida).

## Código de salida

`0` todo ok · `1` hay alertas · `2` hay críticos · `3` no había nada que inspeccionar (por ejemplo,
ningún Android conectado). Útil para RMM o scripts.

## Indicadores y umbrales (computadoras)

| Actividad (cronograma) | Indicador | Umbral → estado | Acción |
|---|---|---|---|
| Diagnóstico de temperaturas | Temperatura del procesador | > 85 °C en uso o > 60 °C en reposo (laptop > 90 °C) → alerta | Pasta térmica y limpieza |
| Revisión de ventiladores y sistemas de refrigeración | Ventiladores (si el sistema los expone) | detenido → crítico | Cambiar ventilador |
| Evaluación del estado de discos duros y SSD | Espacio libre por volumen | < 15 % → alerta; < 5 % → crítico | Liberar espacio |
| | Salud S.M.A.R.T. / estado del disco | «Precaución» / desgaste > 80 % / sectores reasignados > 0 → alerta; «Malo» / fallo previsto → crítico | Cambiar disco |
| | Disco del sistema es HDD | HDD → alerta (repotenciación) | Cambiar a SSD |
| Diagnóstico de memoria RAM | Pantallas azules / errores de hardware (WHEA, MCE) en 30 días | ≥ 1 → alerta | Ejecutar prueba de memoria |
| | RAM instalada | < 8 GB → alerta (repotenciación) | Ampliar RAM |
| Revisión de baterías y cargadores | Capacidad de batería (laptop) | < 60 % de la de diseño → alerta | Cambiar batería |
| | Autonomía estimada (laptop) | < 1 h → alerta | Cambiar batería |
| | Apagados inesperados en 30 días | ≥ 3 → alerta | Revisar fuente, cargador o regulador |
| | Desfase del reloj respecto a internet | > 2 min → alerta | Revisar pila de la placa |
| Verificación de puertos y conexiones | Dispositivos con error (USB, audio, cámara, red) | ≥ 1 → alerta | Revisar puerto o cable; limpiar contactos |
| | Velocidad de enlace de red cableada | 100 Mbps en tarjeta de 1 Gbps, o 10 Mbps → alerta | Revisar cable o puerto |
| Evaluación del rendimiento | Tiempo de arranque | > 120 s → alerta | Quitar programas de arranque que no se usan |
| | Programas que arrancan con el equipo | se listan (informativo) | — |
| Comprobación de actualizaciones y protección informática | Días desde la última actualización instalada | > 30 → alerta; > 90 → crítico | Actualizar |
| | Antivirus activo | ninguno → crítico | Activar antivirus |
| | Firmas del antivirus | > 7 días → alerta | Actualizar firmas |
| | Activación del sistema / Office | no activado → alerta | Activar |
| Verificación de respaldos | Días desde el último respaldo detectado | > 30 → alerta; ninguno → crítico | Respaldar |
| Registro del estado / actualización del inventario | Fabricante, modelo, serie, CPU, RAM, discos, SO | informativo | Anotar en el inventario |
| Vida útil, obsolescencia, repotenciación, reemplazo | Antigüedad (fecha de BIOS o del equipo) | > 5 años → alerta; > 8 → crítico (evaluar reemplazo) | Evaluar repotenciación o reemplazo |
| | Sistema operativo sin soporte | sin soporte → crítico | Actualizar o reemplazar |

## Periféricos y otros equipos

| Equipo | Indicador | Umbral → estado | Acción |
|---|---|---|---|
| Impresora | Nivel de tinta o tóner (SNMP o driver) | < 15 % → alerta | Pedir repuesto |
| | Estado / error detectado | atasco, sin papel, puerta abierta, error de servicio → alerta | Revisar |
| | Contador de páginas | informativo | Anotar y comparar con el anterior |
| UPS | Autonomía estimada | < 5 min → alerta | Cambiar batería |
| | Carga | > 80 % → alerta | Quitar equipos no críticos |
| Monitor | Año de fabricación (EDID) | > 8 años → alerta | Evaluar cambio |
| Router / switch / AP | Comunidad SNMP `public` o acceso por Telnet/HTTP sin cifrar | abierto → alerta | Cambiar clave / cerrar |
| | Pérdida de paquetes al equipo | > 1 % → alerta | Revisar cable o equipo |
| | Tiempo encendido (uptime) | < 1 día sin reinicio programado → alerta | Revisar caídas |
| Internet | Velocidad de descarga | < 70 % de lo contratado → alerta | Reportar al proveedor |
| Cámara / grabador | Puerto RTSP / web responde | no → crítico | Correctivo (F3) |
| | Desfase de hora | > 1 min → alerta | Corregir hora |
| Tableta / celular | Salud de batería | < 80 % → alerta | Cambiar batería |
| | Almacenamiento libre | < 15 % → alerta | Liberar |
| | Parche de seguridad | > 90 días → alerta | Actualizar |
| | Bloqueo de pantalla | sin bloqueo → alerta | Configurar |

Lo que solo se puede ver o tocar (polvo, cables pelados, batería hinchada, óxido, manchas en la
pantalla) se queda en el formato F1/F2: la herramienta no lo reemplaza.
