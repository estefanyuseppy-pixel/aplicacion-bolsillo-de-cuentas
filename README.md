# Bolsillo

App verde para llevar tus cuentas personales: ingresos, gastos y ahorro, al estilo de Money Manager.

Funciona como un artifact de Claude: https://claude.ai/artifact/PDkovVefWdgttuSPRCFgAH

## Qué hace

- Registro con número de celular y PIN de 4 números (el PIN se guarda cifrado con SHA-256).
- Cada persona entra con su cuenta de Claude y ve solo sus propios movimientos.
- Vistas: **Diario** (movimientos por día), **Estadísticas** (gastos, ingresos o ahorro por categoría) y **Cuentas** (saldo por cuenta y total ahorrado).
- Se bloquea sola después de 3 minutos en segundo plano.

## Archivos

- `index.html`: toda la app (HTML, CSS y JavaScript, sin dependencias ni compilación).
- `icono-bolsillo.png`: ícono verde de la app (1024×1024).

## Datos

La app guarda los datos en la base de datos del artifact:

- `data/users/<id>/perfil`: celular y hash del PIN.
- `data/users/<id>/lists/movs/<id>`: cada movimiento (`tipo`, `monto`, `fecha`, `categoria`, `cuenta`, `nota`, `creado`).

Fuera de claude.ai la página se abre, pero no puede guardar nada.
