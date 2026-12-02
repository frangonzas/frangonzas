<p align="center">
  <img src="assets/fran-gonzas-sistemas.svg" alt="Fran Gonzas — Software, sistemas y hardware. Del dispositivo a la aplicación: integración, diagnóstico y verificación." width="100%" />
</p>

# Fran Gonzas

Trabajo en **electrónica, desarrollo de software, integración de sistemas e ingeniería inversa**, con especial interés en la relación entre aplicaciones, sistemas operativos, protocolos y hardware. Mi portfolio reúne firmware embebido, instrumentación y observación RF/SDR, interfaces para Linux/Kali, macOS y Windows, laboratorios de seguridad defensiva y visualización de datos públicos.

Me interesa que una solución pueda comprenderse, reproducirse y mantenerse: identificar el problema, comprobar la compatibilidad de cada componente, construir la integración y documentar qué se ha probado y bajo qué condiciones.

**[Proyectos y documentación](docs/PROYECTOS.md)** · **[Enfoque de ingeniería](docs/INGENIERIA.md)** · **[Galería técnica](docs/GALERIA.md)** · **[Web personal](https://frangonzas.github.io/)**

## Proyectos destacados

### [DarkFran RF Firmware · Baofeng UV-5RH Pro Max](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX)

Investigación de firmware **5RHBK V0.11 BF** sobre la plataforma de referencia BK4819/ARM Cortex-M4. **DarkFran 1.9.1 RF Precision** incorpora telemetría de batería, RSSI estimado, medidor S, retención de pico, indicadores de ruido y glitch, filtro EMA Q4 y pantalla RF TOOLS en español. La aplicación ocupa 61.268 de 61.440 bytes; conserva 172 bytes libres. Instalación, comunicación serie y lectura CHIRP verificadas; validación física específica pendiente. La versión 2.0 RC permanece sin instalación confirmada.

**C · Python · ARM Thumb-2 · Ingeniería inversa · RF · Punto fijo**  
[Proyecto](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX) · [Arquitectura](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX/blob/main/docs/ARQUITECTURA.md) · [Validación](https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX/blob/main/docs/VALIDACION.md)

### [ProxLab Studio · Proxmark3 para Kali Linux](https://github.com/frangonzas/PROXMARK3)

Interfaz de escritorio en español para RFID/NFC, con conexión automática, diagnóstico del dispositivo, exploración HF/LF y registro local de sesiones. La edición **1.0.3** incorpora el cliente Iceman **v4.23346** correspondiente al firmware inspeccionado, resolviendo una incompatibilidad de protocolo con el cliente anterior de Kali.

**Python · PyQt6 · Linux · USB/serie · RFID/NFC**  
[Instalación y código](https://github.com/frangonzas/PROXMARK3) · [Distribución 1.0.3](https://github.com/frangonzas/PROXMARK3/releases/tag/v1.0.3) · [Verificación](https://github.com/frangonzas/PROXMARK3/blob/main/INFORME_VERIFICACION.md)

### [NanoVNA-H · Edición española](https://github.com/frangonzas/Nano-VNA-H)

Adaptación al español del firmware **1.2.27**, con menús y pantalla de versión personalizados. El repositorio documenta la variante de hardware utilizada, la reconstrucción del firmware y las comprobaciones sobre el dispositivo. Incluye capturas obtenidas por USB.

**C · STM32 · Firmware · Instrumentación RF**  
[Código, parche y compilación](https://github.com/frangonzas/Nano-VNA-H) · [Menú en el dispositivo](https://github.com/frangonzas/Nano-VNA-H/blob/main/docs/pantalla-menu-principal-es.png)

### [ESP32 Marauder · Edición española V4](https://github.com/frangonzas/ESP32Marauder)

Localización comunitaria de la interfaz de **ESP32 Marauder v1.20.0** para el perfil v6.1/v6.2. Se documentan el origen del binario, los cambios de cadenas, los hashes y la reconstrucción de la adaptación. La galería muestra el firmware ejecutándose en el dispositivo de prueba.

**ESP32 · Localización de firmware · Python · Verificación de binarios**  
[Documentación](https://github.com/frangonzas/ESP32Marauder) · [Galería](https://github.com/frangonzas/ESP32Marauder/blob/main/docs/GALERIA.md) · [Edición V4](https://github.com/frangonzas/ESP32Marauder/releases/tag/es-v4.0.0)

NanoVNA-H y ESP32 Marauder son adaptaciones no oficiales: se mantienen los créditos y las licencias de sus proyectos originales. En Marauder, la adaptación publicada modifica cadenas del binario; no se presenta como una recompilación propia del firmware original.

## Software, sistemas y laboratorios de investigación

| Proyecto | Trabajo documentado | Plataforma y tecnologías |
|---|---|---|
| [Onyx RF Lab · Windows](https://github.com/frangonzas/Onyx-RF-Lab-Windows) | Observación RF con HackRF, espectro, cascada temporal y contexto BLE | Windows · C# · .NET 8 · WPF |
| [Onyx Flipper Lab](https://github.com/frangonzas/Onyx-FlipperZero-Lab) | Aplicación de auditoría defensiva, mediciones y resúmenes de sesión | Flipper Zero · C · SDK/uFBT |
| [Wardrive Track](https://github.com/frangonzas/Wardrive-Track) | Análisis local de capturas Wi-Fi/BLE y registros GPS; exportación cartográfica | Linux · macOS · Windows · Python |
| [BTC·ORB](https://github.com/frangonzas/BTC-ORB) | Explorador de datos públicos de Bitcoin, transacciones, UTXO y visualización de muestras de mempool | Web · HTML · CSS · JavaScript |
| [Swift Crypto Lab](https://github.com/frangonzas/Swift-Crypto-Lab) | Ejemplo educativo de cifrado autenticado y pruebas con CryptoKit | Plataformas Apple · Swift |
| [OnyxKode Security Lab](https://github.com/frangonzas/OnyxKode-Security-Lab) | Validación de mensajes, autorización y límites de confianza | Swift · Investigación defensiva |

## Tecnologías y áreas de especialización

**C · Python · Swift · C# · JavaScript · ARM Thumb-2 · STM32 · ESP32 · PyQt6 · .NET 8/WPF · CryptoKit · USB/serie · RFID/NFC · SDR/HackRF · Git/GitHub**

Las tecnologías se citan por su utilización en proyectos públicos documentados, no como certificaciones profesionales.

## Una muestra del trabajo

<table>
<tr>
<td width="50%" valign="top">
<strong>NanoVNA-H · Menús en español</strong><br/><br/>
<a href="https://github.com/frangonzas/Nano-VNA-H"><img src="https://raw.githubusercontent.com/frangonzas/Nano-VNA-H/main/docs/pantalla-menu-principal-es.png" alt="Captura del menú principal en español del NanoVNA-H" width="100%" /></a><br/>
<sub>Captura del dispositivo publicada en su repositorio.</sub>
</td>
<td width="50%" valign="top">
<strong>ProxLab Studio · Interfaz de exploración</strong><br/><br/>
<a href="https://github.com/frangonzas/PROXMARK3"><img src="https://raw.githubusercontent.com/frangonzas/PROXMARK3/main/docs/capturas/explorador-demostracion.png" alt="Explorador de ProxLab Studio en modo demostración con datos sintéticos" width="100%" /></a><br/>
<sub>Modo demostración. Los datos de esta imagen son sintéticos.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>DarkFran · Identidad visual de arranque</strong><br/><br/>
<a href="https://github.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX"><img src="https://raw.githubusercontent.com/frangonzas/BAOFENG-UV-5RH-PRO-MAX/main/docs/imagenes/darkfran-arranque.png" alt="Recurso gráfico original de arranque DarkFran" width="100%" /></a><br/>
<sub>Recurso empleado en el firmware; no es una fotografía del equipo.</sub>
</td>
<td width="50%" valign="top">
<strong>ESP32 Marauder · Edición española V4</strong><br/><br/>
<a href="https://github.com/frangonzas/ESP32Marauder"><img src="https://raw.githubusercontent.com/frangonzas/ESP32Marauder/main/docs/images/arranque_v4.webp" alt="Fotografía de la pantalla de arranque del Marauder ES V4" width="100%" /></a><br/>
<sub>Fotografía publicada del dispositivo con la adaptación instalada.</sub>
</td>
</tr>
</table>

[Ver la galería y el origen de cada imagen →](docs/GALERIA.md)

## Áreas de trabajo

| Área | Enfoque |
|---|---|
| **Sistemas operativos** | Integración de aplicaciones en Linux/Kali, macOS y Windows; dependencias, permisos y distribución por plataforma. |
| **Hardware y firmware** | Comunicación USB/serie, identificación de versiones, compatibilidad y recuperación documentada. |
| **RF e instrumentación** | Observación de señales, lectura de protocolos y presentación de medidas con sus límites. |
| **Software de escritorio** | Interfaces, manejo de errores, estados de conexión y persistencia local. |
| **Seguridad y privacidad** | Validación, autorización, minimización de datos y uso de primitivas de plataforma. |
| **Entrega y mantenimiento** | Pruebas, compilación, CI, versiones, documentación y atribución de componentes. |

## Cómo abordo un proyecto

1. **Definir:** objetivo, entorno, versiones y condiciones de funcionamiento.
2. **Diagnosticar:** separar interfaz, cliente, transporte, firmware y dispositivo.
3. **Construir:** integrar componentes con responsabilidades y errores comprensibles.
4. **Verificar:** combinar pruebas automatizadas y comprobaciones físicas cuando hay hardware disponible.
5. **Documentar:** publicar requisitos, evidencias, limitaciones y pasos de reproducción.

[Enfoque técnico y criterios de verificación →](docs/INGENIERIA.md)

## Colaboración

Para preguntas o propuestas, abre una incidencia en el repositorio correspondiente e incluye el entorno, la versión y una reproducción del problema. Para vulnerabilidades, utiliza la [política de divulgación](SECURITY.md).

Los laboratorios de seguridad y RF se orientan a aprendizaje, investigación defensiva y equipos propios o autorizados. Las garantías de un proyecto dependen de su versión y del entorno documentado; una captura no sustituye a una prueba reproducible.

---

**Fran Gonzas** · Electrónica, software, sistemas embebidos e ingeniería inversa  
Portfolio basado en proyectos públicos · Información revisada el **2 de diciembre de 2026**.
