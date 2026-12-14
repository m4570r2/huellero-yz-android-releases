# Huellero YZ · Android

[![Descargar APK](https://img.shields.io/badge/Descargar-APK-2E7D32?style=for-the-badge&logo=android&logoColor=white)](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/Huellero_YZ.apk)
[![Última versión](https://img.shields.io/github/v/release/m4570r2/huellero-yz-android-releases?label=Versi%C3%B3n&style=for-the-badge)](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest)
[![Plataforma](https://img.shields.io/badge/Plataforma-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/m4570r2/huellero-yz-android-releases/releases)

**Sistema de control de asistencia laboral y portal móvil del trabajador.**

Repositorio oficial de distribución de la aplicación Android de **Huellero YZ**, desarrollado por **Miguel Ángel González**, ingeniero en informática.

Este repositorio permite descargar la aplicación, consultar el historial de versiones, verificar la integridad del instalador y acceder al canal de actualizaciones. Está destinado a trabajadores, supervisores, personal autorizado y equipos de soporte informático.

> **Importante:** este es un repositorio de distribución, no de desarrollo. El acceso público a la APK no concede acceso a información laboral, cuentas, terminales ni servicios internos de ninguna organización.

## Accesos rápidos

| Recurso | Enlace |
| --- | --- |
| Descargar aplicación Android | [Huellero_YZ.apk](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/Huellero_YZ.apk) |
| Última versión publicada | [Ver última release](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest) |
| Historial de versiones | [Ver todas las releases](https://github.com/m4570r2/huellero-yz-android-releases/releases) |
| Información para el actualizador | [version.json](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/version.json) |
| Comprobación de integridad | [SHA256.txt](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/SHA256.txt) |

## Índice

- [1. Acerca de Huellero YZ](#1-acerca-de-huellero-yz)
- [2. Guía del usuario](#2-guía-del-usuario)
- [3. Instalación en Android](#3-instalación-en-android)
- [4. Actualizaciones](#4-actualizaciones)
- [5. Preguntas frecuentes y solución de problemas](#5-preguntas-frecuentes-y-solución-de-problemas)
- [6. Privacidad y uso responsable](#6-privacidad-y-uso-responsable)
- [7. Documentación técnica](#7-documentación-técnica)
- [8. Arquitectura del sistema](#8-arquitectura-del-sistema)
- [9. Distribución mediante GitHub Releases](#9-distribución-mediante-github-releases)
- [10. Versionado y actualizador](#10-versionado-y-actualizador)
- [11. Integridad y firma de la APK](#11-integridad-y-firma-de-la-apk)
- [12. Operación y mantenimiento](#12-operación-y-mantenimiento)
- [13. Soporte y autoría](#13-soporte-y-autoría)

---

## 1. Acerca de Huellero YZ

Huellero YZ es una plataforma de gestión de asistencia laboral que integra una aplicación móvil Android, terminales de marcación y un sistema web centralizado. Su objetivo es facilitar el registro de asistencia, la consulta de información personal y la gestión de procesos laborales autorizados.

La aplicación Android actúa como **portal móvil del trabajador** y como medio de identificación por código QR ante terminales compatibles. El reconocimiento biométrico facial corresponde al componente de terminales del ecosistema; no debe confundirse con una función de reconocimiento facial realizada necesariamente desde el teléfono.

La plataforma está diseñada para operar en entornos con múltiples establecimientos, sucursales y dispositivos de asistencia. Las funciones disponibles dependen de la versión instalada, la configuración de la organización, los permisos de la cuenta y la disponibilidad del servidor.

## 2. Guía del usuario

### 2.1. Funciones del portal móvil

| Función | Descripción |
| --- | --- |
| Código QR | Presentación del identificador habilitado para marcar asistencia en una terminal compatible. |
| Asistencia personal | Consulta de registros propios y de la información de asistencia disponible. |
| Horarios | Visualización de turnos y jornadas asignadas cuando el servicio los proporciona. |
| Trámites laborales | Solicitudes y envío de respaldos según los procedimientos habilitados por la organización. |
| Permisos y licencias | Consulta y gestión de solicitudes conforme a las opciones disponibles y al flujo de aprobación. |
| Notificaciones | Consulta de avisos y novedades cuando la función esté habilitada. |
| Actualizaciones | Acceso al mecanismo de actualización de la aplicación. |

La disponibilidad y denominación exacta de los módulos pueden variar. Las solicitudes no equivalen a una aprobación automática. El personal autorizado revisa y resuelve los trámites en el sistema de gestión correspondiente.

### 2.2. Primer acceso

1. Instala Huellero YZ desde este repositorio oficial.
2. Abre la aplicación.
3. Sigue las indicaciones de acceso y vinculación del dispositivo que aparezcan en pantalla.
4. Utiliza únicamente las credenciales o datos de activación proporcionados por tu organización.
5. Comprueba que el perfil mostrado corresponde a tu identidad.
6. Si no puedes acceder, contacta al encargado de soporte o de recursos humanos de tu empresa.

No crees cuentas alternativas ni utilices los datos de otro trabajador para resolver problemas de acceso.

### 2.3. Cómo marcar asistencia con QR

1. Abre la aplicación y accede a tu cuenta.
2. Localiza el código QR de identificación en la pantalla correspondiente.
3. Presenta la pantalla del teléfono ante el lector o cámara de una terminal Huellero YZ autorizada.
4. Espera el resultado de la validación en la terminal.
5. Comprueba que la marcación fue aceptada y que los datos corresponden a tu identidad.

Mostrar el QR no confirma por sí mismo que la asistencia quedó registrada. Es necesario comprobar el resultado de la terminal. Si aparece un error o una marcación no se refleja, informa al personal autorizado antes de repetirla innecesariamente.

**Buenas prácticas:** mantén la pantalla limpia, aumenta el brillo si el lector tiene dificultades, evita reflejos y no compartas capturas de tu código QR. La clasificación de entradas, salidas, colación y otros eventos depende de las reglas del sistema central.

### 2.4. Consulta de asistencia y horarios

Desde las funciones habilitadas del portal puedes revisar tus registros y jornadas. Si detectas una marcación faltante, una hora incorrecta o una diferencia en tu horario, solicita la revisión por el canal definido por tu empresa. La aplicación no autoriza al trabajador a alterar unilateralmente los registros de asistencia.

### 2.5. Trámites y documentos

Cuando el módulo de trámites esté disponible, selecciona el tipo de solicitud, completa los antecedentes solicitados y adjunta los respaldos necesarios. Revisa el estado posteriormente. La aprobación de permisos, vacaciones u otros trámites corresponde a los responsables autorizados; evita enviar documentos personales mediante los Issues públicos de GitHub.

## 3. Instalación en Android

### Requisitos

- Teléfono o tableta Android compatible con la versión distribuida.
- Espacio disponible para descargar e instalar la APK.
- Conexión a Internet para la descarga y para las operaciones que requieran comunicación con el servidor.
- Cuenta o autorización válida de la organización que utiliza Huellero YZ.

La rama Android del proyecto ha utilizado Android 9 (API 28) como mínimo y API 35 como objetivo. Soporte debe comprobar los requisitos exactos en la APK publicada antes de garantizar compatibilidad con un dispositivo concreto.

### Instalación paso a paso

1. Desde el teléfono, abre [Descargar Huellero YZ](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/Huellero_YZ.apk).
2. Descarga el archivo `Huellero_YZ.apk`.
3. Abre el archivo desde el navegador o la carpeta Descargas.
4. Si Android impide instalarlo, revisa el permiso **Instalar aplicaciones desconocidas** para el navegador o gestor de archivos utilizado. El nombre de la opción puede variar según la marca y versión de Android.
5. Autoriza esa fuente solo si has comprobado que la descarga proviene de este repositorio y que corresponde a la aplicación oficial.
6. Pulsa **Instalar** y espera la confirmación de Android.
7. Abre Huellero YZ y sigue el procedimiento de acceso.
8. Desactiva el permiso de instalación de aplicaciones desconocidas para esa fuente cuando ya no lo necesites.

No desactives Play Protect ni otras protecciones generales de Android. Si el sistema advierte de un problema de seguridad, consulta con soporte antes de continuar.

> El archivo correcto es `Huellero_YZ.apk`. Los enlaces `Source code (zip)` y `Source code (tar.gz)` generados por GitHub no son instaladores Android.

## 4. Actualizaciones

### Actualización desde la aplicación

Huellero YZ dispone de un mecanismo de distribución y actualización basado en GitHub Releases. Cuando la aplicación detecte una versión compatible más reciente, sigue las indicaciones que muestre. Android puede solicitar autorización para instalar la actualización; la instalación automática sin intervención depende de las capacidades y políticas del dispositivo y no se garantiza en un teléfono convencional.

### Actualización manual

1. Abre [la última versión](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest).
2. Descarga `Huellero_YZ.apk`.
3. Abre la APK e instala la actualización **sobre la aplicación existente**.
4. Vuelve a abrir Huellero YZ y verifica el acceso, la vinculación y el funcionamiento del QR.

Una actualización normal requiere el mismo identificador de aplicación y una firma compatible. Está diseñada para conservar los datos locales y la vinculación del dispositivo en actualizaciones compatibles. El resultado también depende del estado de la cuenta, el servidor y los cambios de la versión instalada.

**No desinstales la aplicación ni borres sus datos como primer intento de actualización.** Esto podría eliminar información local o requerir una nueva vinculación.

## 5. Preguntas frecuentes y solución de problemas

| Problema | Qué hacer |
| --- | --- |
| No se descarga la APK | Comprueba tu conexión y entra desde el enlace oficial de la última release. |
| Android bloquea la instalación | Revisa la fuente de instalación y las políticas de seguridad; consulta con soporte si aparece una alerta. |
| Aparece «Aplicación no instalada» | Comprueba compatibilidad, espacio, versión y firma. No desinstales sin indicación de soporte. |
| No puedo iniciar sesión | Revisa la conexión y tus datos de acceso; solicita recuperación o revisión a la organización. |
| No aparece el QR | Comprueba que la cuenta y el dispositivo estén habilitados y que la aplicación pueda comunicarse con el servicio. |
| La terminal no lee el QR | Ajusta brillo y posición, limpia la pantalla y solicita revisión de la terminal si persiste. |
| La marcación no figura en el portal | Comprueba que la terminal confirmó el registro; puede existir una demora de sincronización. Comunica la incidencia. |
| La actualización vuelve a solicitarse | Comprueba la versión realmente instalada; si el aviso persiste, informa a soporte. |
| Cambié de teléfono | Solicita el procedimiento autorizado de vinculación o recuperación de acceso. |
| Una solicitud no cambia de estado | Consulta al responsable de su aprobación; no generes solicitudes duplicadas sin necesidad. |
| No tengo Internet | Algunas operaciones requieren conexión. La capacidad offline de las terminales no implica que todos los módulos móviles funcionen sin Internet. |

## 6. Privacidad y uso responsable

El acceso al repositorio es público, pero la información laboral del sistema es de acceso restringido. La APK no debe utilizarse para acceder a datos ajenos, evadir controles de asistencia ni suplantar a otros usuarios.

- Utiliza únicamente la cuenta y el dispositivo autorizados.
- No compartas credenciales, códigos QR, tokens ni capturas que expongan información personal.
- Protege el teléfono mediante bloqueo de pantalla y actualizaciones de seguridad.
- Informa a soporte en caso de pérdida, robo o cambio de dispositivo.
- No publiques RUT, fotografías, registros de asistencia, documentos médicos, comprobantes ni diagnósticos con información sensible en GitHub.

El tratamiento de datos laborales y biométricos corresponde a la organización responsable y a las políticas y obligaciones legales aplicables. Este README no sustituye un aviso de privacidad, un reglamento interno ni una acreditación o certificación oficial del sistema de asistencia.

---

## 7. Documentación técnica

### 7.1. Identificación del componente

| Parámetro | Valor |
| --- | --- |
| Producto | Huellero YZ |
| Componente | Aplicación Android / portal del trabajador |
| Identificador Android | `cl.carnesdiaz.huellero.yz` |
| Formato de distribución | APK |
| Compilación del proyecto | Gradle / Android SDK |
| Automatización de desarrollo | GitHub Actions |
| Canal de distribución | GitHub Releases |
| Archivo de actualización | `version.json` |
| Archivo de comprobación | `SHA256.txt` |
| Algoritmo de integridad | SHA-256 |
| Plataforma cubierta por este repositorio | Android |
| Desarrollador | Miguel Ángel González |

### 7.2. Referencia de una publicación

La release `v07.14.0.19-714019` sirve como referencia del formato de publicación. La versión vigente debe consultarse siempre mediante [releases/latest](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest), no mediante una versión fija en esta documentación.

| Campo | Ejemplo de referencia |
| --- | --- |
| versionName | `07.14.0.19` |
| versionCode | `714019` |
| Tag | `v07.14.0.19-714019` |
| APK | `Huellero_YZ.apk` |

[Consultar release de referencia](https://github.com/m4570r2/huellero-yz-android-releases/releases/tag/v07.14.0.19-714019).

## 8. Arquitectura del sistema

### 8.1. Ecosistema funcional

```mermaid
flowchart TD
    U[Trabajador] --> A[Aplicación Android]
    A -->|Identificación QR| T[Terminal de asistencia]
    U -->|Reconocimiento facial en terminal compatible| T
    A <-->|Servicios autorizados| S[Servidor central / API]
    T <-->|Sincronización de registros y catálogos| S
    T <-->|Persistencia local y operación offline según configuración| L[(SQLite local)]
    S <-->|Persistencia central| D[(Base de datos central)]
    S <--> W[Dashboard web / gestión laboral]
    R[GitHub Releases] -->|APK y metadatos de actualización| A
```

Diagrama conceptual: no representa rutas privadas, servidores físicos, credenciales, topologías internas ni un contrato completo de API.

| Componente | Responsabilidad principal |
| --- | --- |
| Android | Portal personal, identificación QR y distribución de actualizaciones. |
| Terminal de asistencia | Captura de marcaciones y reconocimiento biométrico facial cuando está habilitado. |
| API central | Autenticación, autorización, comunicación y sincronización entre componentes. |
| Dashboard web | Supervisión, administración laboral y revisión de registros conforme a permisos. |
| Base de datos central | Persistencia de información laboral y operativa. |
| SQLite de terminal | Almacenamiento local y soporte de operación sin conexión, según configuración y catálogo disponible. |
| GitHub Releases | Distribución pública de instaladores y metadatos; no almacena los registros laborales del sistema. |

La arquitectura distingue la disponibilidad del catálogo de identificación de la asignación laboral por sucursal. La autorización de acceso y las reglas de negocio deben verificarse en el servidor, no depender exclusivamente de controles visuales del cliente.

### 8.2. Separación de responsabilidades y repositorios

```mermaid
flowchart LR
    P[Desarrollo Android privado] --> C[Compilación y pruebas CI/CD]
    C --> F[Firma Android]
    F --> V[Validación de versión e integridad]
    V --> R[Repositorio público de releases]
    R --> A[Dispositivos Android]
```

El flujo anterior describe la separación esperada entre desarrollo, validación y distribución. No expone los workflows privados ni afirma que cada control esté automatizado en todas las compilaciones.

El repositorio público **no debe contener** código fuente de componentes privados, configuraciones de producción, claves de firma, tokens de GitHub, credenciales de bases de datos, copias de datos laborales ni respaldos biométricos. La configuración de hosting, las migraciones de base de datos y el mantenimiento de terminales pertenecen a sus correspondientes entornos de desarrollo y operación.

## 9. Distribución mediante GitHub Releases

El canal público mantiene los archivos de instalación y los metadatos necesarios para la distribución de la aplicación. El uso de nombres de activos estables evita modificar los enlaces de descarga en cada publicación.

| Activo | Finalidad |
| --- | --- |
| `Huellero_YZ.apk` | Instalador de Android. |
| `version.json` | Metadatos consultados por el mecanismo de actualización. |
| `SHA256.txt` | Referencia de integridad de la APK. |
| Notas de release | Descripción de cambios, mejoras y advertencias de la versión. |

GitHub genera además archivos ZIP y TAR.GZ a partir del contenido del repositorio. No representan el código fuente privado de la aplicación y no deben confundirse con la APK.

### 9.1. URLs estables

```text
https://github.com/m4570r2/huellero-yz-android-releases/releases/latest
https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/Huellero_YZ.apk
https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/version.json
https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download/SHA256.txt
```

Estos enlaces apuntan a los activos de la release que GitHub identifica como `latest`. Para diagnósticos reproducibles se debe usar el tag específico y los activos de esa misma publicación.

## 10. Versionado y actualizador

### 10.1. Política de versiones

- `versionName`: versión visible para el usuario, por ejemplo `07.14.0.19`.
- `versionCode`: entero utilizado por Android para ordenar versiones; debe aumentar en nuevas publicaciones destinadas a actualizar instalaciones existentes.
- Tag Git: identificación de la publicación, por ejemplo `v07.14.0.19-714019`.
- `packageName`: identificador estable del producto Android.

No debe asumirse que cada segmento del nombre de versión tiene un significado SemVer estricto. El control de actualizaciones debe utilizar el código de versión y verificar el identificador del paquete y la compatibilidad.

### 10.2. Consulta de metadatos

Desde PowerShell:

```powershell
$base = 'https://github.com/m4570r2/huellero-yz-android-releases/releases/latest/download'
Invoke-RestMethod "$base/version.json" | ConvertTo-Json -Depth 10
```

La referencia conocida contiene `packageName`, `versionCode` y `versionName`. Para conocer los demás campos y su formato exacto, consultar el JSON de la release. No sustituir el esquema del actualizador sin coordinar cambios con el cliente Android.

### 10.3. Flujo de actualización esperado

```mermaid
flowchart TD
    I[Aplicación instalada] --> M[Consultar metadatos de publicación]
    M --> C{¿Versión superior y compatible?}
    C -->|No| N[Continuar con versión actual]
    C -->|Sí| A[Informar o iniciar actualización según política]
    A --> D[Descargar APK oficial]
    D --> H{¿Integridad válida?}
    H -->|No| E[Cancelar instalación e informar error]
    H -->|Sí| P[Solicitar instalación a Android]
    P --> F{¿Android acepta paquete y firma?}
    F -->|No| E
    F -->|Sí| R[Reabrir aplicación y verificar operación]
```

Este diagrama expresa el flujo funcional y los controles que debe respetar el actualizador. No sustituye una auditoría del código de la versión instalada.

## 11. Integridad y firma de la APK

La publicación incluye una referencia SHA-256 para verificar que el archivo descargado coincide con el distribuido. La coincidencia del hash verifica integridad frente a esa referencia; no sustituye la autenticación de su origen ni la validación de la firma Android.

### 11.1. Verificación en Windows PowerShell

El siguiente procedimiento obtiene la release vigente una sola vez, descarga ambos activos de ese mismo tag y compara el hash calculado con `SHA256.txt`.

```powershell
$ErrorActionPreference = 'Stop'
$repo = 'm4570r2/huellero-yz-android-releases'
$release = Invoke-RestMethod "https://api.github.com/repos/$repo/releases/latest"
$apkAsset = $release.assets | Where-Object name -eq 'Huellero_YZ.apk' | Select-Object -First 1
$hashAsset = $release.assets | Where-Object name -eq 'SHA256.txt' | Select-Object -First 1
if (-not $apkAsset -or -not $hashAsset) { throw 'Faltan activos de la publicación.' }
$dir = Join-Path $env:TEMP ('HuelleroYZ-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $dir | Out-Null
$apk = Join-Path $dir 'Huellero_YZ.apk'
$hashFile = Join-Path $dir 'SHA256.txt'
Invoke-WebRequest $apkAsset.browser_download_url -OutFile $apk
Invoke-WebRequest $hashAsset.browser_download_url -OutFile $hashFile
$expected = [regex]::Match((Get-Content $hashFile -Raw), '(?i)\b[0-9a-f]{64}\b').Value
if (-not $expected) { throw 'El archivo SHA256.txt no contiene un hash válido.' }
$actual = (Get-FileHash $apk -Algorithm SHA256).Hash
if ($actual -ine $expected) { throw 'SHA-256 NO COINCIDE. No instalar.' }
Write-Host "SHA-256 correcto. APK: $apk" -ForegroundColor Green
```

### 11.2. Firma Android

Una actualización debe conservar la identidad de firma compatible con las instalaciones anteriores. La clave privada de firma debe permanecer protegida fuera del repositorio público y contar con respaldo seguro y controlado.

Con Android SDK Build Tools, el equipo técnico puede revisar la firma y el certificado:

```powershell
apksigner verify --verbose --print-certs .\Huellero_YZ.apk
```

Comparar la huella del certificado con una referencia oficial previamente validada. Una firma técnicamente válida no identifica por sí sola al desarrollador esperado. El estado `Verified` de un commit de GitHub tampoco equivale a la verificación de la firma de la APK.

## 12. Operación y mantenimiento

### 12.1. Diagnóstico mediante ADB (personal técnico)

Con Android Platform Tools instalado, depuración USB autorizada y el teléfono conectado:

```powershell
adb devices
adb shell getprop ro.build.version.sdk
adb shell dumpsys package cl.carnesdiaz.huellero.yz | Select-String 'versionName=|versionCode='
```

Instalación de prueba sobre una instalación compatible:

```powershell
adb install -r .\Huellero_YZ.apk
```

No utilizar `adb uninstall`, `pm clear` ni procedimientos de downgrade sobre dispositivos de producción sin un diagnóstico previo, autorización y plan de recuperación. Deshabilitar la depuración USB cuando termine el mantenimiento si ya no es necesaria.

### 12.2. Lista de control previa a una publicación

Procedimiento recomendado para el equipo de desarrollo:

- [ ] Compilar desde una revisión identificable del repositorio de desarrollo.
- [ ] Aumentar `versionCode` y actualizar `versionName` de forma consistente.
- [ ] Confirmar el identificador del paquete y los niveles de API.
- [ ] Firmar la APK con la identidad autorizada para el canal de distribución.
- [ ] Verificar la firma y calcular SHA-256.
- [ ] Generar `version.json` de acuerdo con el esquema que utiliza el actualizador.
- [ ] Probar instalación limpia y actualización sobre una versión anterior.
- [ ] Comprobar acceso, conservación de vinculación, QR, navegación y cierre/reapertura de la aplicación.
- [ ] Validar estados de error, pérdida de conexión y recuperación.
- [ ] Crear una release como borrador y adjuntar los tres activos.
- [ ] Comprobar que los nombres y las versiones coincidan y que no haya secretos en los archivos.
- [ ] Publicar la release y verificar los enlaces `latest` desde un dispositivo de prueba.
- [ ] Documentar cambios, incidencias conocidas y procedimientos de recuperación.

### 12.3. Consulta de publicaciones con GitHub CLI

```powershell
gh release list --repo m4570r2/huellero-yz-android-releases
gh release view --repo m4570r2/huellero-yz-android-releases
gh release download --repo m4570r2/huellero-yz-android-releases --pattern 'Huellero_YZ.apk' --pattern 'SHA256.txt' --pattern 'version.json'
```

El equipo autorizado debe gestionar la publicación mediante el flujo de compilación y firma del proyecto Android. No publicar compilaciones sin validar ni modificar los activos de una versión ya distribuida de forma silenciosa. Si se requiere corregir una publicación, emitir una versión identificable y documentar el cambio. Para recuperar un cliente Android no se debe asumir que es posible instalar una versión con `versionCode` inferior conservando todos sus datos.

## 13. Soporte y autoría

### Soporte al trabajador

Contacta primero al encargado de TI, recursos humanos o responsable de asistencia de tu organización. Para facilitar el diagnóstico, indica el modelo del dispositivo, versión de Android, versión de Huellero YZ, descripción del error y pasos para reproducirlo. Comparte registros o capturas únicamente por canales privados autorizados y elimina datos sensibles que no sean necesarios.

### Reporte técnico

Los errores generales que no incluyan datos personales o información interna pueden comunicarse mediante [GitHub Issues](https://github.com/m4570r2/huellero-yz-android-releases/issues), si ese canal está habilitado. Los problemas de seguridad, autenticación, biometría o exposición de información deben comunicarse de forma privada al responsable técnico.

### Desarrollo

**Miguel Ángel González** · Ingeniero en informática  
Desarrollo, arquitectura y mantenimiento de Huellero YZ.

- [Perfil del desarrollador en GitHub](https://github.com/m4570r2)
- [Repositorio oficial de distribución Android](https://github.com/m4570r2/huellero-yz-android-releases)

### Distribución y derechos de uso

La publicación de instaladores no implica la publicación del código fuente de la aplicación ni concede por sí misma una licencia de código abierto. El acceso al sistema está sujeto a las autorizaciones y condiciones que establezca su responsable. No se declara una licencia específica en este documento.

---

**Huellero YZ — Control de asistencia y gestión laboral.**  
Canal oficial de distribución Android · Descarga siempre desde [GitHub Releases](https://github.com/m4570r2/huellero-yz-android-releases/releases/latest).
