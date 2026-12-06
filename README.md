# AAG Finance 360º — v1.0 Financial Core

Aplicación PWA personal, autónoma y sin dependencias externas. Diseñada para Android y ordenador. Todo el código está incluido. No requiere APIs, cuenta de IA, ni un servidor de base de datos.

## Instalar en GitHub Pages

1. Descomprime `AAG-Finance-360-v1.0.zip` en el ordenador.
2. En GitHub, crea un repositorio nuevo, por ejemplo `aag-finance`. Si utilizas GitHub Free, elige **Public** para publicar con Pages. El repositorio debe contener solo los archivos de la aplicación, nunca tus extractos, copias, contraseñas ni datos reales. El código será público, no la base de datos local del navegador.
3. En el repositorio, selecciona **Add file > Upload files**. Sube el contenido de la carpeta descomprimida, de modo que `index.html`, `app.js`, `core.js`, `style.css`, `sw.js` y `manifest.webmanifest` estén en la raíz (no dentro de otra carpeta). Confirma con **Commit changes**.
4. Ve a **Settings > Pages**. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main` y carpeta `/(root)`. Guarda. Cuando GitHub indique que está publicado, abre la URL que aparece, normalmente `https://TU-USUARIO.github.io/aag-finance/`.
5. En tu Samsung, abre esa URL en Chrome, menú ⋮ > **Instalar aplicación** o **Añadir a pantalla de inicio**. En un ordenador, abre la misma URL en Chrome o Edge. La disponibilidad del botón de instalación depende del navegador.

Alternativa para probar en el ordenador sin GitHub: si tienes Python, abre una terminal en la carpeta y ejecuta `python -m http.server 8000`. Abre `http://localhost:8000`. No abras el HTML directamente desde el explorador, porque la PWA y el cifrado requieren un contexto compatible. La base local de localhost no es la misma que la de GitHub Pages.

## Primer arranque

La aplicación arranca con una demostración ficticia de seis meses. Explora todas las pestañas. Cuando quieras comenzar con tus datos, pulsa **Empezar desde cero**. Se elimina toda la demo.

1. En **Patrimonio**, añade cada cuenta con un alias, fecha inicial y saldo al comienzo de ese día (antes del primer movimiento que vayas a importar). No introduzcas tu IBAN si no lo necesitas.
2. Descarga los extractos CSV desde cada entidad, preferiblemente 6–12 meses de historial. Registra el saldo inicial correspondiente a la primera fecha del extracto. Importa una cuenta cada vez.
3. En **Movimientos**, pulsa **Importar CSV**. Elige cuenta, archivo, codificación, separador y, si hay cabecera informativa del banco, filas a omitir. Selecciona las columnas de fecha, concepto, importe con signo (o debe/haber), formato de fecha y separador decimal. Revisa la previsualización, errores y coincidencias antes de confirmar. La plantilla incluida es ficticia; usa fechas actuales si la pruebas en otro periodo.
4. Revisa la clasificación. Los conceptos desconocidos o ambiguos quedan pendientes. Puedes editar cada movimiento y guardar una regla basada en su concepto. Para traspasos entre tus cuentas se sugieren parejas de importes opuestos con fechas cercanas; deben confirmarse. Un Bizum o transferencia a terceros puede ser un gasto, no una transferencia propia.
5. Registra fondos y ETF con valor de mercado, capital neto aportado, clase de activo y TER; inmuebles con valoración y coste de adquisición; deudas con capital pendiente, TIN y meses restantes. Las valoraciones y saldos de deuda son **manuales**. No se actualizan por el mero hecho de importar un movimiento.
6. Configura los presupuestos en Movimientos, los objetivos de ahorro en Planificación y los parámetros del índice en Ajustes. Los valores iniciales (edad 34, ahorro objetivo 25 %, fondo de emergencia 6 meses, aportación 850 €/mes, gasto futuro 2.000 €/mes, rentabilidad real 3 % y retirada 3,5 %) son editables e ilustrativos, no una evaluación de tus finanzas.
7. Guarda un cierre patrimonial y una copia de seguridad al finalizar cada mes.

## Criterios contables

- El saldo de cada cuenta es saldo inicial + movimientos desde la fecha inicial hasta hoy. Importa todos los movimientos del periodo y concilia con el saldo real del banco. Evita contabilizar tanto compras de tarjeta como el cargo de liquidación sin clasificarlo correctamente.
- Ingresos: entradas externas clasificadas como ingreso. Consumo: gastos clasificados (los abonos de gastos reducen el consumo). Ahorro económico = ingresos − consumo. Caja libre = ahorro − amortización neta de principal. Las aportaciones a fondos, transferencias propias y disposiciones de deuda no son ingresos ni consumo. La variación de caja registrada incluye todos los tipos.
- Para contabilizar una cuota de hipoteca, usa el desglose de intereses y principal del banco. Edita el movimiento original para dejar un componente, añade el otro por el importe restante y comprueba que la suma coincide con el cargo inicial. Actualiza el saldo de deuda con el extracto de la entidad.
- Patrimonio neto = saldo de cuentas + valor de fondos/ETF + valor de inmuebles − saldos de deuda. Las aportaciones a inversión no actualizan automáticamente el valor de los fondos. Registra los valores actuales de cada activo para evitar descuadres.
- Duplicados: se comparan cuenta, fecha, concepto e importe, contando ocurrencias. Coincidencias entre transacciones realmente diferentes son posibles; revisa la conciliación. No hay identificadores específicos de bancos todavía.
- Índice AAG: ponderación inicial de 25/20/20/15/10/10 % para ahorro, liquidez, deuda, crecimiento, diversificación y presupuesto. Los subindicadores sin datos se omiten y se muestra la cobertura. La liquidez usa hasta tres meses previos con registros y sin movimientos pendientes; no puede verificar si los extractos contienen el mes completo. El crecimiento compara patrimonio actual con el cierre previo al mes de análisis. La concentración se estima por clase declarada, sin analizar la composición interna de los fondos. Es una heurística, no un índice oficial.
- Rentabilidad simple de inversiones: valor de mercado menos capital neto aportado. No es TIR ni TWR. El TER se estima sobre el valor de mercado actual. No hay fiscalidad ni precios automáticos.
- El simulador de hipotecas emplea amortización francesa con tipo constante. Compara amortizar con invertir el mismo capital (incluida comisión), reinvirtiendo cuotas liberadas en ambos casos. Los resultados son escenarios teóricos; no incluyen cambios de tipos, seguros, impuestos adicionales ni volatilidad.
- Independencia financiera: euros de hoy, aportaciones al final de mes constantes en términos reales, capital objetivo = gasto anual / tasa de retirada. Se excluye vivienda habitual del capital inicial; se usa el valor de los fondos como punto de partida editable. No se incorpora pensión pública, ni riesgo de secuencia de rendimientos.

## Privacidad y copias

IndexedDB almacena datos localmente en cada navegador y origen web. No se envían a ningún servidor ni a ninguna IA; no hay analítica externa. La base local **no está cifrada por la aplicación**: usa bloqueo y cifrado del dispositivo, y no compartas tu perfil de navegador. Las exportaciones CSV e informes TXT son archivos sin cifrar.

En Ajustes > Copia cifrada, elige una contraseña larga y única; se genera un archivo JSON cifrado AES-256-GCM con derivación PBKDF2 SHA-256 (310.000 iteraciones, sal aleatoria). La contraseña no se almacena y no se puede recuperar. Guarda varias copias fuera del navegador. Restaurar reemplaza todos los datos de ese origen. No borres datos del navegador sin copia previa. Si usas móvil y ordenador, transfiere la copia cifrada manualmente; no hay sincronización automática. Evita mantener la app abierta y editando simultáneamente en varias pestañas del mismo navegador.

## Alcance y validación

Incluye dashboard, balances, presupuesto, importador genérico CSV con previsualización, reglas, sugerencias de transferencias, exportación mensual, fichas, simuladores, objetivos, análisis local por reglas, cierres y copia cifrada. El coach generativo, conexión bancaria, sincronización, precios de mercado, TIR/TWR y fiscalidad avanzada se reservan para siguientes versiones.

Validado con `node test-core.cjs` y comprobaciones de sintaxis de JavaScript. El entorno de generación bloqueó las pruebas de navegador por política de navegación, por lo que la instalación PWA, la importación interactiva, la persistencia y el ciclo cifrado/restauración están implementados pero pendientes de prueba real. Prueba primero con datos ficticios. El formato de cada banco debe validarse individualmente. No es una aplicación auditada de seguridad ni asesoramiento financiero.
