# Ticket WiFi Print (App Android para Tablet)

Aplicación nativa Android (**Kotlin + Jetpack Compose + Material 3**) diseñada para **tablets Android** que permite crear, previsualizar, guardar e imprimir **tickets, recibos y facturas** directamente en **impresoras térmicas Wi-Fi (58 mm y 80 mm)** mediante comandos **ESC/POS por TCP/IP (puerto 9100)** sin necesidad de apps intermedias ni PC.

## Funciones incluidas

- **Diseño adaptativo para tablet:**
  - En horizontal / pantalla ancha: barra lateral (`NavigationRail`) y vista dividida en 2 paneles (editor a la izquierda y vista previa realista del papel térmico a la derecha).
  - En vertical / pantalla estrecha: navegación inferior con cambio rápido entre editor y vista previa.
- **Impresión directa Wi-Fi ESC/POS:**
  - Conexión directa por socket TCP a la IP y puerto (por defecto `9100`) de la impresora.
  - Soporte configurable para **58 mm (32 columnas)** y **80 mm (48 columnas)**.
  - Codificación seleccionable para tildes y `ñ`: **CP858 (recomendado)**, **CP1252**, **UTF-8** y **ASCII sin tildes**.
  - Corte automático de papel (`GS V 66 0`), avance de líneas al final, número de copias (1x–3x), prueba de conexión y ticket de prueba.
- **Editor completo de comprobantes:**
  - Tipo de documento (`Ticket de venta`, `Recibo`, `Factura`).
  - Artículos con cantidad ajustable (`-` / `+`), precio unitario y subtotales automáticos.
  - Método de pago (`Efectivo`, `Tarjeta`, `Transferencia`, `Otro`), datos opcionales de cliente, descuento %, IVA % (incluido o sumado) y notas.
- **Historial de tickets guardados (offline):**
  - Guarda automáticamente cada ticket emitido con numeración correlativa (`#0001`, `#0002`, ...).
  - Buscador por número, cliente, artículo o notas.
  - Vista previa completa, **Reimprimir en 1 toque**, **Duplicar al editor** y eliminar.
- **Personalización del negocio:**
  - Nombre, subtítulo/sucursal, ID fiscal (RFC/RUT/CUIT/NIT), dirección, teléfono, moneda, IVA por defecto y mensaje de pie de página.

## Cómo generar e instalar el APK en tu tablet

### Opción 1: Con Android Studio (en tu PC)
1. Instala [Android Studio](https://developer.android.com/studio).
2. Abre la carpeta `TicketWifiPrint` desde **File > Open**.
3. Espera a que termine la sincronización de Gradle.
4. Conecta tu tablet Android por USB (con Depuración USB activada) y pulsa **Run**, o genera el instalador desde **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Copia el archivo `app/build/outputs/apk/debug/app-debug.apk` a tu tablet e instálalo.

### Opción 2: Sin instalar nada en tu PC (GitHub Actions)
El proyecto ya incluye el flujo [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml):
1. Sube esta carpeta a un repositorio en GitHub.
2. Ve a la pestaña **Actions** en GitHub y espera a que termine el workflow **Build Android APK** (ejecuta las pruebas unitarias y compila el APK automáticamente).
3. Descarga el archivo **TicketWifiPrint-debug-apk** desde los artefactos del workflow e instálalo en tu tablet Android.

## Cómo configurar tu impresora térmica Wi-Fi

1. Asegúrate de que tu **tablet** y tu **impresora térmica** estén conectadas a la **misma red Wi-Fi**.
2. Obtén la **dirección IP** de tu impresora (normalmente se obtiene imprimiendo una hoja de autoprueba manteniendo presionado el botón `FEED` mientras enciendes la impresora, o mirando los dispositivos conectados en tu router).
3. En la app, abre la pestaña **Impresora**:
   - Ingresa la **IP** (ej. `192.168.1.100`) y el **Puerto** (`9100` en la mayoría de impresoras térmicas).
   - Selecciona el ancho de papel (**58 mm** o **80 mm**).
   - Pulsa **Probar conexión** y luego **Ticket de prueba**.
4. Si las tildes o la `ñ` salen con símbolos raros en el ticket de prueba, cambia la opción **Codificación de caracteres** entre `CP858`, `CP1252`, `UTF-8` o `ASCII sin tildes` y vuelve a imprimir la prueba.
