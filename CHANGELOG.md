# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **recursion**: profundidad máxima antes del Stack Overflow con el marco de gcc -fstack-usage (QoL #870) (`8993d27`)

### Cambiado

- **analyzer**: extraer funciones C con AST de yutani.ts_queries y simplificar masking (`ac71f00`)
- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`b24881e`)

### Corregido

- **trace**: motivos ciertos y programas de varios archivos (`3fd93a4`)
- **trace**: explicar por qué no hay traza en lugar de mostrar un resultado vacío (`e815a8d`)
- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`8dfc714`)
- **plugin**: informar a ripley la versión real de sebastian (`a0f37d1`)

### Documentación

- **readme**: actualizar información de contacto (`4b19251`)
- **manual**: opción --include de report (`81f127a`)
- **manual**: opciones --include y --source, y causas de que no haya traza (`560cc39`)
- **manual**: código de salida de trace cuando no hay traza (`c23ec99`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`ec7ec21`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`de5991e`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`637fa4c`)

### Mantenimiento

- **deps**: actualizar pines de dependencias con yutani en INGCOM-UNRN (`5167f82`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`ced4a1e`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`d790df5`)
- **deps**: actualizar URL de yutani a INGCOM-UNRN y agregar extra [c] (`b0efa30`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`3b3a12d`)
- **ruff**: exigir las reglas B (bugbear, sin B008) (`d44b731`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`56a2aad`)
- **deps**: subir yutani a 31f79c9 y las herramientas de las que depende (`0b3fd57`)
- **deps**: subir nostromo a 6469841 (N-NOSTROMO-01, N-ECO-10) (`acb01f5`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`badec41`)
- **deps**: declarar daedalus y nostromo como extras en lugar de importarlos de carpetas hermanas (N-ECO-01) (`5cca221`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`c8a17e7`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`17b78e4`)
- incorporar manual de uso integral y referencia tecnica (sebastian) (`0094268`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`82b0f77`)
