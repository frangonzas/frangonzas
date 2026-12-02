# Proyectos públicos

Inventario editorial revisado el **2 de diciembre de 2026**, a partir de los README públicos de los proyectos. Las versiones se citan como documentadas por cada repositorio; no se presentan como una auditoría independiente ni como un calendario de futuras entregas.

| Proyecto | Tipo de trabajo | Versión o edición documentada | Documentación |
|---|---|---|---|
| [DarkFran RF Firmware](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX) | Ingeniería inversa y extensión de firmware embebido | 1.9.1 RF Precision; 2.0 RC no instalada | Arquitectura, memoria, procesamiento RF, integridad, validación y compatibilidad |
| [ProxLab Studio](https://github.com/frangonzas/PROXMARK3) | Aplicación de escritorio e integración con cliente Proxmark3 | 1.0.3; cliente Iceman v4.23346 | Instalación, informe, pruebas, fuentes y distribución |
| [NanoVNA-H](https://github.com/frangonzas/Nano-VNA-H) | Localización de firmware y personalización de interfaz | Edición española v2 sobre firmware 1.2.27 | Hardware comprobado, parche, compilación y capturas por USB |
| [ESP32 Marauder](https://github.com/frangonzas/ESP32Marauder) | Localización mediante cambios controlados de cadenas del binario | Edición española V4 sobre v1.20.0 | Instalación, galería, hashes y reconstrucción de la adaptación |
| [Onyx RF Lab Windows](https://github.com/frangonzas/Onyx-RF-Lab-Windows) | Aplicación de observación RF con contexto BLE | 1.0.1, según README | Requisitos HackRF, compilación y galería |
| [Onyx Flipper Lab](https://github.com/frangonzas/Onyx-FlipperZero-Lab) | Aplicación externa de auditoría defensiva | 3.0.0, mantenimiento según README | Compilación uFBT, arquitectura, módulos e informes |
| [Wardrive Track](https://github.com/frangonzas/Wardrive-Track) | Análisis local de capturas y registros GPS | 0.3.0 | Instalación, formatos, exportaciones y pruebas |
| [BTC·ORB](https://github.com/frangonzas/BTC-ORB) | Exploración y visualización de datos públicos de Bitcoin | 0.2 | Scanner, UTXO, muestras de mempool, metodología y capturas |
| [Swift Crypto Lab](https://github.com/frangonzas/Swift-Crypto-Lab) | Laboratorio educativo de criptografía de plataforma | Ejemplo CryptoEnvelope | AES.GCM, pruebas y límites de gestión de claves |
| [OnyxKode Security Lab](https://github.com/frangonzas/OnyxKode-Security-Lab) | Investigación defensiva y validación de mensajes | Módulo SecureMessageValidator | Arquitectura, modelo de confianza y pruebas |

## Autoría y procedencia

Las adaptaciones de NanoVNA-H y ESP32 Marauder conservan sus proyectos originales como referencia y sus licencias correspondientes. ProxLab utiliza un cliente RRG/Iceman distribuido con su atribución y fuentes. Los detalles se mantienen en los repositorios de cada proyecto.

DarkFran documenta una modificación experimental de firmware propietario de referencia; el repositorio público contiene documentación, no imágenes de firmware ni código pendiente de licenciar. BTC·ORB analiza datos públicos; las conexiones entre transacciones no demuestran identidad o control común, y las muestras de mempool no representan un flujo completo.

Los laboratorios educativos no se presentan como servicios de producción ni como sistemas criptográficos certificados.

## Información de cada entrega

Para utilizar un proyecto, consulta primero la arquitectura, plataforma, dependencias, versión y documentación de instalación de su repositorio. Para proponer cambios o reportar fallos, aporta una reproducción y evita incluir datos sensibles en las incidencias públicas.
