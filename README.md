# Mis gastos

App web instalable (PWA) para controlar gastos y ahorrar. HTML + JS sin dependencias ni build.
Pensada para Android (Chrome o Samsung Internet), con tema palo rosa y modo oscuro.

**Los datos viven solo en el teléfono** (almacenamiento local de la app). El código no trae
ningún dato personal: el nombre, el sueldo y los gastos se ingresan en la app y no salen del teléfono.

## Qué hace

| Pantalla | Para qué |
|---|---|
| Asistente | Arma todo desde cero: nombre, sueldo, cuentas fijas, deudas en cuotas, metas de ahorro y topes por categoría |
| Inicio | Saludo, **cuánto puedes gastar hoy**, tu semana (racha y reto), consejos de ahorro, cómo se reparte la plata, cuentas por pagar |
| + | Anotar un gasto en segundos |
| Gastos | Lista por día y análisis (comparación con el mes anterior, categorías, medios de pago, 6 meses) |
| Cuentas | Cuentas del mes, fijas, deudas y gastos adicionales |
| Ahorro | Varias metas con objetivo y fecha, aportes y retiros |
| Mi plan | Proyección a 12 meses, regla 50/30/20, dónde recortar y próximos pasos |
| Seguimiento | Al abrir: cierre de mes, revisión semanal con reto y aviso del día de pago |

## Instalar en el teléfono (Samsung Galaxy)

1. Abrir la dirección de la app en **Chrome**.
2. Tocar **Instalar la app** (en la pantalla de bienvenida o en ⚙ Ajustes), o bien
   menú **⋮ → Agregar a la pantalla principal → Instalar**.
   En Samsung Internet: **≡ → Agregar página a → Pantalla de inicio**.
3. Abrirla desde el ícono y tocar **Configurar desde cero**.

Si se desinstala la app o se borran los datos del navegador, se pierde todo: en Ajustes →
**Guardar respaldo**, guardarlo en Google Drive de vez en cuando.

## Publicar cambios

Subir `VERSION` en `sw.js` (y `VERSION_APP` en `app.js`), commit y push. El service worker
busca primero en la red, así que el teléfono toma la versión nueva al abrir la app con señal.
