# MiPlata

App personal de finanzas para llevar en un solo lugar mis ingresos, gastos, préstamos, el dinero que guardo de otras personas y la tarjeta de crédito. Funciona en el navegador (computador y celular) y se publica con GitHub Pages.

## Qué hace

- **La franja de Inicio:** toda la plata que hay en las cuentas, dividida en lo que está libre, lo que se lleva el próximo pago de la tarjeta y lo que es de otras personas (rayado).
- **Mi dinero vs. dinero en custodia.** Separa la plata que es mía de la que otras personas me dan a guardar (por ejemplo, la de mi mamá o la de un grupo). Un gasto puede pagarse con dinero propio o con el de alguien más, y se descuenta de quien corresponde. La app avisa si a esa persona no le alcanza lo que tiene guardado.
- **Plata de una persona:** al tocar *De Mamá* (o de quien sea) en la franja de Inicio se ve de dónde salió y en qué se fue lo que le guardo, con el saldo después de cada movimiento.
- **Registro rápido:** en Inicio y en el botón + salen los gastos que más se repiten en los últimos 90 días (Didi, Uber…). Solo se escribe el valor; la categoría y la forma de pago ya vienen puestas.
- **Saldo por cuenta:** cada movimiento dice de qué cuenta salió o a cuál llegó (Nequi, RappiCuenta, bolsillos, efectivo), y Inicio muestra cuánto hay en cada una. *Mover entre cuentas* pasa plata de una a otra sin cambiar el total.
- **Pagos fijos:** lo que se paga cada mes, con su día y valor. Inicio muestra los que faltan y se marcan solos al registrar un gasto con ese nombre.
- **Ingresos por fuente:** trabajo, Airbnb y otros.
- **Gastos por categoría**, con búsqueda en todos los movimientos y filtros por tipo. En *Movimientos* también salen los préstamos y los abonos.
- **Tarjeta de crédito.**
  - Cada compra se registra como un gasto con su categoría real y su número de cuotas.
  - Las cuotas siguen el corte del banco (día 20): una compra hecha del 20 en adelante cobra su primera cuota en el corte del mes siguiente. El día se cambia en `CARD_CUT_DAY`, en `index.html`.
  - El pago mensual se registra aparte: baja el dinero disponible y la deuda, pero no se cuenta como gasto (las compras ya se contaron).
  - La pantalla *Tarjeta* muestra cuánto va a cobrar cada corte, cuántas cuotas faltan de cada compra y los pagos hechos.
  - *Próximo pago* suma las cuotas y las compras del corte que viene, y muestra cuánta plata queda libre al apartarlo. No incluye los intereses que agrega el banco.
  - La app muestra la deuda total, que debe coincidir con el "saldo utilizado" del banco.
- **Préstamos** (presté / me prestaron) con abonos parciales editables. Un préstamo puede marcarse como pagado con la tarjeta.
- **Me pagaron:** el pago de una persona se reparte solo entre lo que debe, de lo más viejo a lo más nuevo. Lo que sobra se guarda como regalo o como custodia.
- **Pagar una deuda con plata guardada:** si a quien debe le guardo plata, al registrar el pago se puede elegir *De lo que le guardo*. Baja su custodia, salda la deuda y no cambia el saldo de ninguna cuenta. Es un solo registro: si se borra el abono, la plata vuelve a su custodia.
- **Enviar cuenta:** arma la cuenta de una persona con cada préstamo, su motivo, los abonos con fecha, lo que queda y lo que le tengo guardado. Se envía como PDF o como texto para WhatsApp (en el computador se descarga o se copia).
- **Exportar movimientos:** a Excel o PDF, por fechas, por tipo y según de quién es la plata. Con la plata de una sola persona incluye el saldo después de cada movimiento.
- **Dividir un gasto:** la parte de la otra persona puede quedar como deuda (se crea el préstamo) o salir de lo que le guardo (se registra como gasto con su plata). Si lo guardado no alcanza, el resto queda como deuda.
- **Cuadre de cuentas:** se escriben los saldos reales de cada cuenta y la deuda real de la tarjeta. La app muestra en qué cuenta está la diferencia y permite crear un ajuste visible para dejarla igual a la realidad.
- **Tendencias** mes a mes (ingresos, gastos y balance), tema claro/oscuro y diseño adaptado a celular.

## Dónde quedan los datos

**Este repositorio no contiene datos financieros.** Solo tiene el código de la app.

- Los datos se guardan en el navegador de cada dispositivo (`localStorage`).
- Opcionalmente se sincronizan entre dispositivos con Firebase Firestore. La configuración de Firebase y el código de sincronización se pegan desde *Ajustes → Sincronización en la nube* en cada dispositivo, y no se suben al repositorio.
- Desde *Ajustes → Exportar y respaldar* se puede descargar todo en un archivo `.json` o importarlo. Importar **reemplaza** los datos actuales.

> No subas al repositorio archivos de respaldo (`miplata-*.json`) ni la configuración de Firebase: el repositorio es público.

## Uso

- **Computador:** abrir la URL de GitHub Pages.
- **Android (Chrome):** abrir la URL → menú ⋮ → *Agregar a la pantalla principal* / *Instalar app*. Queda con su ícono, como una app.
- Cada cambio se guarda solo. Con la sincronización activa, lo que se registra en un dispositivo aparece en el otro al momento. Lo que se guarda sin conexión sube a la nube al recuperarla.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (React precompilado, estilos y lógica en un solo archivo) |
| `manifest.webmanifest` | Permite instalarla en el celular con nombre e ícono |
| `icon-192.png`, `icon-512.png` | Íconos de la app |

## Publicar cambios

Reemplazar `index.html` (y los demás archivos si cambian) en la rama `main`. GitHub Pages publica en uno o dos minutos. En el celular, cerrar la app y volver a abrirla para cargar la versión nueva **antes de registrar movimientos**.
