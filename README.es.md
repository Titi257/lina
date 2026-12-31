<div align="center">

<img src="lina-icon.png" width="128" alt="Lina"/>

# Lina

[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md) · **🇪🇸 Español** · [🇩🇪 Deutsch](README.de.md)

Un softphone SIP nativo para macOS: claro, rápido y privado.

[**⬇︎ Descargar Lina.dmg**](https://github.com/Titi257/lina/releases/latest/download/Lina.dmg)

</div>

---

Haz y recibe llamadas en tu Mac con cualquier operador SIP o centralita (Asterisk, FreePBX, 3CX, OVH y otros). Aplicación universal (Intel y Apple Silicon). La interfaz está en once idiomas (español, inglés, francés, alemán, italiano, portugués de Brasil, neerlandés, turco, ruso, polaco y ucraniano), según el idioma de tu Mac o el que elijas en los Ajustes de Lina.

- **Llamadas que funcionan:** espera, transferencia ciega y asistida, llamada en espera con cambio de línea en un clic, teclado DTMF, indicador de buzón de voz, motivo claro cuando una llamada falla (ocupado, número desconocido).
- **Lina contesta por ti (Lina Pro):** pregunta a los desconocidos su nombre y el motivo de la llamada, y después tu Mac suena con la respuesta en pantalla (macOS 26, chip de Apple). También toma un mensaje cuando no contestas.
- **Transcripción en directo (Lina Pro):** la conversación se escribe en pantalla durante la llamada, en tu Mac (macOS 26, chip de Apple).
- **Sin eco en los altavoces:** habla sin auriculares, la otra persona no se oye a sí misma.
- **Llamar con un clic:** los números de tu navegador, CRM o Contactos (enlaces `tel:`, `callto:`, `sip:`) llaman con Lina.
- **Llamadas salientes bajo control:** permite solo ciertos prefijos, o prohíbe algunos (tarificación adicional, internacional); los números de emergencia siempre pasan.
- **Llamadas no deseadas detenidas:** lista de bloqueo de números y prefijos, rechazo de llamadas ocultas si lo pides, números comerciales y de tarificación adicional señalados a partir de los planes de numeración públicos, atajo para rechazar sin dejar tu trabajo.
- **Una línea que dice por qué falla:** el asistente de conexión comprueba la dirección del servidor, su respuesta y tu identificación, y te dice qué cambiar. Hay guías de configuración para muchos operadores y centralitas en el [sitio web](https://lina-softphone.com/es).
- **Mensajes de texto** entre usuarios SIP del mismo operador o centralita (SIP MESSAGE), y voz HD con G.722 y Opus.
- **Seguridad comprobable:** señalización TLS y voz SRTP, con un indicador honesto que solo dice «cifrado» cuando la voz realmente lo está. Como opción, cifrado de extremo a extremo (ZRTP) con una clave que tu operador no tiene, si la otra persona usa Lina, Linphone u otra aplicación con ZRTP y si tu centralita o tu operador transmite la voz sin abrirla.
- **Hecha para Mac:** barra de menús, notificaciones con Responder y Rechazar, modo No molestar, atajo global (⌃⌥Espacio) para responder o colgar, actualizaciones automáticas.
- **Privada:** sin cuenta ni telemetría. Las contraseñas se quedan en el llavero de macOS y todo lo demás en tu Mac.

### Gratis y Pro

La versión gratuita no tiene límite de tiempo y gestiona una cuenta SIP. Cada instalación nueva incluye **14 días de Lina Pro**.

**Lina Pro, 29 € por usuario, pago único** (actualizaciones de la versión principal adquirida incluidas):
grabación de llamadas, nombres, fotos y listas de los Contactos del Mac, varias cuentas SIP, transferencia asistida, conferencia a tres, transcripción de las llamadas grabadas en tu Mac, extensiones supervisadas (BLF) con captura de llamadas, hasta 30 llamadas simultáneas, ficha del CRM en cada llamada, llamadas registradas en HubSpot o Pipedrive, lista de destinos impuesta por la organización (MDM), historial de las últimas 50.000 llamadas con exportación CSV, estadísticas de llamadas, horario de disponibilidad, notas de llamada y llamadas pendientes, grabación automática de llamadas, resumen de cada llamada grabada escrito en tu Mac (macOS 26 o posterior), directorio de equipo compartido desde un archivo y directorio de la empresa (LDAP, Active Directory).

[Comprar Lina Pro](https://lina-softphone.com/es#acheter)

## Requisitos

- macOS 14 (Sonoma) o posterior, Mac Intel o Apple Silicon.
- Una cuenta SIP de un operador o una centralita.

## Instalación

1. Descarga **`Lina.dmg`** desde la [última versión](https://github.com/Titi257/lina/releases/latest).
2. Ábrelo y arrastra **Lina** a **Aplicaciones**.
3. Abre Lina y añade tu cuenta SIP en **Cuentas**.

O con [Homebrew](https://brew.sh):

```sh
brew install --cask titi257/tap/lina
```

## Enlaces

- Web: [lina-softphone.com/es](https://lina-softphone.com/es)
- Política de privacidad: [lina-softphone.com/es/confidentialite](https://lina-softphone.com/es/confidentialite)
- Contrato de licencia: [EULA.md](EULA.md) (en francés), [versión en español](https://lina-softphone.com/es/licence)
- Soporte: contact@kevin-boileux.com

Este repositorio solo distribuye la aplicación. Lina es software propietario de KB Digital Services LLC.
