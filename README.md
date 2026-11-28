BAR CONTROL — App para el celular de Dumar
==========================================

Qué es
------
Una app que se instala en Android desde Chrome. Funciona sin internet.
Todos los datos (productos, ventas, clientes, pagos y fotos de comprobantes)
se guardan SOLO dentro del celular. No hay servidor ni base de datos externa.

Archivos (súbelos todos juntos, sin carpetas)
---------------------------------------------
index.html               la app completa
sw.js                    permite que abra sin internet
manifest.webmanifest     nombre e ícono de la app instalada
icon-192.png, icon-512.png, icon-maskable-512.png   íconos


PASO 1 — Publicar los archivos una sola vez (gratis, 10 minutos)
----------------------------------------------------------------
Android solo instala apps web que se abren desde una dirección https.
Esa dirección solo entrega el programa; los datos nunca salen del celular.

Con GitHub Pages (recomendado, gratis y permanente):
 1. Entra a https://github.com y crea una cuenta gratis (o usa la tuya).
 2. Botón "+" arriba a la derecha → "New repository".
    Nombre: bar-control · Public · "Create repository".
 3. En la página del repositorio: "uploading an existing file".
    Arrastra los 6 archivos de arriba → "Commit changes".
 4. Settings → Pages → Source: "Deploy from a branch" →
    Branch: main · carpeta: / (root) → Save.
 5. Espera 1–2 minutos. La dirección será:
    https://TU-USUARIO.github.io/bar-control/


PASO 2 — Instalar en el celular de Dumar
----------------------------------------
 1. Abre esa dirección en Google Chrome (no en modo incógnito).
 2. Menú ⋮ → "Instalar app" (o "Agregar a pantalla principal").
 3. Aparece el ícono "Bar Control". Desde ahí se usa como cualquier app,
    con o sin internet.


PASO 3 — Primer uso
-------------------
 1. ⚙️ Ajustes: nombre del bar, banco, número de cuenta, titular, cédula/RUC.
 2. Inventario → "+ Producto": costo sin IVA, margen deseado y precio de venta.
    La app sugiere el precio y muestra el margen real.
 3. Clientes → "+": nombre, celular 09…, cada cuántos días recordar y límite.
 (Para practicar, en Inicio está "Probar con datos de ejemplo";
  luego Ajustes → "Borrar todos los datos" antes de usarla en serio.)


Uso diario
----------
 Vender ......... toca los productos, "Cobrar", elige Efectivo, Transferencia
                  o Crédito (fiado) y el cliente.
 Clientes ....... pestaña "Cobrar hoy": quienes deben y ya les toca recordatorio.
                  Botón WhatsApp → abre el chat con el estado de cuenta escrito.
 Pagos .......... "+" para registrar un abono con la captura de la transferencia.
                  Queda "Por verificar". Solo al tocar "Aplicar pago" (después de
                  ver el dinero en la banca) se descuenta del saldo.
                  Ej.: debía $100, abona $80 → saldo $20.
 Inventario ..... stock, margen, compras al proveedor y conteo físico.


⚠ RESPALDOS (importante)
------------------------
Como los datos viven solo en el celular, si se pierde el teléfono o se borran
los datos de Chrome, se pierde todo. Una vez por semana:
Ajustes → "Hacer respaldo" → guardarlo en Google Drive o enviarlo por WhatsApp.
La app avisa en Inicio cuando pasan 7 días sin respaldo.
Para recuperar: Ajustes → "Restaurar" y elegir el archivo .json.

Nunca desinstales la app ni borres los datos de Chrome sin tener un respaldo.


Actualizar la app en el futuro
------------------------------
Sube el nuevo index.html al mismo repositorio y cambia en sw.js la línea
VERSION = 'barcontrol-v1' por 'barcontrol-v2'. El celular toma la nueva versión
la próxima vez que abra la app con internet. Los datos no se pierden.
