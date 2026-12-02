# Enfoque de ingeniería

Este documento describe la forma de presentar y verificar los proyectos del portfolio. No constituye una certificación profesional, una auditoría externa ni una garantía de compatibilidad universal.

## Integración de extremo a extremo

Una aplicación que controla hardware depende de varias capas:

```mermaid
flowchart LR
    A[Aplicación e interfaz] --> B[Cliente y dependencias]
    B --> C[Sistema operativo y permisos]
    C --> D[Transporte USB o serie]
    D --> E[Firmware y protocolo]
    E --> F[Dispositivo físico]
    F --> G[Observación y medición]
```

Detectar un puerto no equivale a verificar comunicación. Una conexión válida no demuestra que todos los protocolos estén disponibles. Una medida o lectura aislada tampoco certifica todas las funciones de un dispositivo.

El diagnóstico separa estas condiciones y conserva la salida necesaria para reproducir el problema.

## Sistemas operativos y distribución

- **Linux/Kali:** versiones de bibliotecas, arquitectura, paquetes, dispositivos de caracteres y permisos de acceso.
- **macOS:** cliente nativo, dependencias y comunicación con periféricos disponibles en el sistema.
- **Windows:** distribución de aplicaciones de escritorio y requisitos de herramientas o controladores del hardware.
- **Sistemas embebidos:** variante de placa, memoria, revisión de firmware y mecanismo de recuperación.

Son áreas de integración documentadas en los proyectos. El soporte concreto corresponde a cada versión, no a una promesa general para cualquier equipo.

## Qué considero evidencia

| Evidencia | Qué permite afirmar | Qué no demuestra por sí sola |
|---|---|---|
| Prueba automatizada | El caso probado cumple sus comprobaciones en ese entorno | Funcionamiento físico con cualquier dispositivo |
| Compilación correcta | El código produce un artefacto con ese entorno y opciones | Compatibilidad universal o ausencia de defectos |
| Prueba física | El caso registrado funcionó con el hardware y versiones indicados | Soporte de todos los modelos o funciones |
| Captura real | El estado visible que muestra la imagen | Una validación completa del sistema |
| Demostración o simulación | El comportamiento ilustrado con datos controlados | Una lectura obtenida de un dispositivo real |
| Confirmación de un usuario | El funcionamiento que ese usuario ha comunicado | Una medición independiente de toda la aplicación |

## Mantenimiento

Las entregas deben permitir identificar versión, procedencia de componentes, dependencias y límites conocidos. Los cambios a firmware y las adaptaciones de terceros deben conservar atribuciones y distinguir claramente la obra original de la adaptación.

En incidencias se prioriza una reproducción con versiones y salida técnica. Los datos sensibles, claves, identificadores personales y respaldos particulares no pertenecen al portfolio público.

## Caso documentado: ProxLab

El cliente de Kali v4.21611 y el firmware v4.23346 del equipo inspeccionado usaban versiones distintas de la estructura de capacidades. El diagnóstico permitió separar el problema de protocolo del funcionamiento de la interfaz. La distribución 1.0.3 incluye un cliente de la versión correspondiente, conserva el firmware y documenta tanto la verificación física realizada como las pruebas de software.

[Consultar el informe original](https://github.com/frangonzas/PROXMARK3/blob/main/INFORME_VERIFICACION.md).

## Caso documentado: DarkFran RF Precision

La versión 1.9.1 añade un módulo de telemetría y filtrado de punto fijo a una aplicación binaria específica. El trabajo incluye análisis de ARM Thumb-2, identificación de funciones nativas, control del presupuesto de flash y auditoría de saltos. El paquete contiene 61.268 bytes de aplicación, con 172 bytes libres; el módulo reserva 16 bytes de RAM.

La verificación distingue la compilación, las 103.041 transiciones EMA comprobadas en ordenador, los 60 bloques aceptados por el programador y la lectura CHIRP posterior sin diferencias respecto a 1.9. La resolución visual de 0,5 dB no demuestra exactitud absoluta de RF. Las comprobaciones físicas específicas de 1.9.1 siguen pendientes y 2.0 RC no se presenta como instalada.

[Arquitectura](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX/blob/main/docs/ARQUITECTURA.md) · [Validación](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX/blob/main/docs/VALIDACION.md).
