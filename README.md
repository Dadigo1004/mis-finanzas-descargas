# Mis finanzas

App de finanzas personales para Windows. Lee tus estados de cuenta, ordena tus gastos y te arma un plan para pagar tus deudas. Tus datos se quedan en tu computadora.

**[Descargar la versión más reciente](https://github.com/Dadigo1004/mis-finanzas-descargas/releases/latest)**

## Requisitos

- Windows 10 u 11 de 64 bits. No necesitas permisos de administrador.
- Bancos compatibles:
  - **BBVA**: tarjetas de crédito.
  - **Banamex / Citibanamex**: tarjetas de crédito y cuentas de débito.
  - **Digitt**: préstamos.
  - Otros: los de la librería común, o los que tú le enseñes (ver abajo).

## Descargar e instalar

1. Abre el enlace de arriba y baja `MisFinanzas-Setup-X.Y.Z.exe` (los demás archivos no los necesitas).
2. Ábrelo y sigue los pasos.
3. Si Windows muestra **«Windows protegió tu PC»** (el instalador no está firmado), presiona **Más información** → **Ejecutar de todas formas**. Hazlo solo si el enlace te lo mandó alguien de confianza.

## Primer uso

Se abre un asistente: tu nombre como aparece en el banco, cómo recibes tus ingresos (sueldo fijo u honorarios), tus estados de cuenta y el chat (opcional). Puedes omitirlo y repetirlo desde Configuración.

Al terminar, la app te ofrece un **recorrido guiado** de 1 minuto. Cada sección tiene además su propio recorrido (botón **?** junto al título o en **Ayuda → Recorridos**).

**Si trabajas por honorarios** (sin sueldo fijo), elige esa opción en el asistente: la app calcula un ingreso base conservador, reconoce a tus clientes, aparta una parte para impuestos (aproximada; confírmala con tu contador) y te ayuda a repartir los meses buenos. La guía está en **Ayuda → Si trabajas por honorarios**.

Después:

1. En **Revisar gastos**, elige la categoría de lo que la app no reconoció.
2. En **Plan mensual**, organiza tus pagos.
3. En **Plan de pago**, mira cuándo terminas tus deudas.

También puedes arrastrar los PDF de tu banco a **Importar estados**, sin conectar ningún correo.

## Conectar tu correo (opcional)

La app solo lee: no envía, borra ni marca correos. Se conecta directo con tu proveedor.

### Outlook / Hotmail

1. **Configuración → Correo → Outlook / Hotmail → Conectar Outlook**.
2. Abre la página que aparece y escribe el código.
3. Inicia sesión y acepta el permiso de solo lectura.
4. En **Importar estados**, presiona **Sincronizar correo**.

### Gmail

1. Activa la verificación en 2 pasos: https://myaccount.google.com/security
2. Crea una contraseña de aplicación: https://myaccount.google.com/apppasswords
3. **Configuración → Correo → Gmail**: pega tu correo y la contraseña de 16 letras.
4. **Probar conexión** → **Guardar** → en Importar estados, **Sincronizar correo**.

No funciona con cuentas de trabajo o escuela.

### Yahoo / iCloud

Igual que Gmail: crea una contraseña de aplicación en la seguridad de tu cuenta y pégala en **Configuración → Correo**.

Si no aparecen tus estados, revisa que la dirección desde la que escribe tu banco esté en **Remitentes verificados**.

## Chat con Claude (opcional)

Puedes hacerle preguntas sobre tus finanzas. **Se paga por uso**, aparte de cualquier suscripción: una pregunta suele costar unos centavos de dólar. La app tiene un **tope mensual** (5 USD, puedes cambiarlo).

1. Entra a https://platform.claude.com, crea tu cuenta y carga crédito.
2. En **Claves**, presiona **Crear clave** (si pregunta dónde, elige «En otro lugar»).
3. Pégala en **Configuración → Chat con Claude**.

## Actualizaciones

La app avisa cuando hay una versión nueva y la instala con un clic; tus datos se conservan. Para revisar cuando quieras, presiona el número de versión al pie del menú.

## Privacidad

- Tus datos se guardan solo en tu computadora; las contraseñas, en el Administrador de credenciales de Windows.
- Solo si usas el chat se envían a Anthropic tu pregunta y los datos necesarios para contestarla (números de cuenta y nombres de personas en transferencias ocultos).
- Una vez al día la app pregunta a GitHub si hay versión nueva y formatos nuevos, sin enviar tus datos (se puede apagar).

## Seguridad

- **PIN (opcional):** en Configuración → Privacidad y seguridad. Cifra tus datos. Guarda el **código de recuperación**: sin PIN y sin código los datos no se pueden recuperar.
- Activa **BitLocker** o «Cifrado del dispositivo» en Windows si tu equipo lo permite.
- Las actualizaciones van firmadas por el autor; la app no instala una que no lo esté.

## ¿Tu banco no aparece?

Puedes enseñarle a la app a leerlo. No hace falta mandar tu estado de cuenta a nadie.

1. En **Importar estados**, sube el PDF y presiona **Enseñar este formato**.
2. Con clave de Claude, revisa el texto que se enviará (sin nombre, números de cuenta ni dirección) y deja que lo haga. Sin clave, marca tú las partes de un renglón.
3. Comprueba la vista previa y presiona **Guardar formato**.

**Compartirlo:** en **Mis formatos → Compartir formato**, guarda el archivo y mándalo a quien te compartió la app. No lleva movimientos ni datos personales. Si lo aprueba, les llega a todos.

**Pedirlo:** si no te sale, pide ayuda a quien te compartió la app. Los formatos aprobados se bajan solos (o con **Buscar formatos nuevos**).

## Problemas y soporte

1. Abre **Ayuda** dentro de la app: trae las guías y los problemas comunes.
2. Si sigue fallando, presiona **Copiar información para soporte** y pégala en un mensaje a quien te compartió la app.

Gratis para uso personal y no comercial. No es asesoría financiera.
