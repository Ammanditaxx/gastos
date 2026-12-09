# Mis gastos

App web instalable (PWA) para controlar gastos y ahorrar. HTML + JS sin dependencias ni build.
Pensada para Android (Chrome o Samsung Internet), con tema palo rosa y modo oscuro.

**Los datos viven solo en el teléfono** (almacenamiento local de la app). El código no trae
ningún dato personal: el nombre, el sueldo y los gastos se ingresan en la app y no salen del teléfono.

## Qué hace

| Pantalla | Para qué |
|---|---|
| Asistente | Arma todo desde cero: nombre, sueldo, cuentas fijas, deudas en cuotas, metas de ahorro y topes por categoría |
| Inicio | Corto por defecto: campo para anotar o dictar («3 lucas bodega»), **cuánto puedes gastar hoy**, un consejo, gastos rápidos y últimos gastos. El resto en «Ver más del mes»; «Personalizar inicio» elige qué se ve siempre. Guía «Tus primeros pasos» y recordatorio «¿Gastaste algo ayer?» |
| + | Anotar un gasto en segundos |
| Gastos | Lista por día y análisis (comparación con el mes anterior, categorías, medios de pago, 6 meses) |
| Cuentas | Cuentas del mes, fijas, deudas y gastos adicionales |
| Ahorro | Varias metas con objetivo y fecha, aportes y retiros |
| Mi plan | Proyección a 12 meses, regla 50/30/20, dónde recortar y próximos pasos |
| Seguimiento | Al abrir: cierre de mes, revisión semanal con reto y aviso del día de pago |
| Anotar rápido | Gastos favoritos de un toque, sugerencias de lo que se repite y frase escrita o dictada con el micrófono del teclado («5 lucas almuerzo con samsung pay») |
| Buscar | Gastos → 🔍 Buscar: texto, fechas, categoría, medio de pago y montos |
| Mis sueldos | Registro del sueldo de cada mes (pago, adelanto, bruto y descuentos) e historial |
| Privacidad | 👁️ ocultar montos; PIN con desbloqueo por huella opcional. Es un candado de la pantalla: los datos siguen guardados sin cifrar en el teléfono |
| Ajustes | Índice de 8 grupos, cada uno en su pantalla (Atrás vuelve al índice) |
| Pantallas vacías | Explican qué hacer y traen un botón |
| Actualizaciones | Llegan solas al volver a la app; también desde ⚙ → «Buscar actualización» |

## Instalar en el teléfono (Samsung Galaxy)

1. Abrir la dirección de la app en **Chrome**.
2. Tocar **Instalar la app** (en la pantalla de bienvenida o en ⚙ Ajustes), o bien
   menú **⋮ → Agregar a la pantalla principal → Instalar**.
   En Samsung Internet: **≡ → Agregar página a → Pantalla de inicio**.
3. Abrirla desde el ícono y tocar **Configurar desde cero**.

Si se desinstala la app o se borran los datos del navegador, se pierde todo: en Ajustes →
**Guardar respaldo**, guardarlo en Google Drive de vez en cuando.

## Publicar cambios

Las mejoras se hacen primero en la app de Daniel (`../gastos-app`) y se pasan con
`python tools/portar.py <versión>` (carpeta fuera del repo). Después: commit y push.


Subir `VERSION` en `sw.js` (y `VERSION_APP` en `app.js`), commit y push. El service worker
busca primero en la red, así que el teléfono toma la versión nueva al abrir la app con señal.
