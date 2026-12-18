# Acumulado de Nómina

Página web para agregar un periodo de nómina al archivo de acumulado anual (Excel), conservando fórmulas, totales y tablas dinámicas.

**Privacidad:** todo se procesa en el navegador. Los archivos no se suben a ningún servidor ni se guardan; la página no hace ninguna conexión de red (lo impide su propia política de seguridad de contenido) y las librerías van incluidas dentro de `index.html`.

## Uso

1. Carga el **acumulado** (`.xlsx`) y el **reporte de nómina** del periodo (`.xls` o `.xlsx`, tal como sale del sistema).
2. Escribe **Periodo** (col. A), **Mes** (col. B) y **Descripción del periodo** (col. D). El nombre del mes (col. C) se llena solo con la misma convención del archivo (ENERO, FEB, MARZO…).
3. Revisa los avisos y da clic en **Generar acumulado**. Se descarga el archivo con sufijo `_P<periodo>`.

## Qué hace

- Trabaja sobre la **primera pestaña** del acumulado. Inserta una fila por empleado después del último renglón de datos y antes de los totales.
- Pega cada columna de la nómina en la columna del acumulado con el mismo encabezado; los conceptos se relacionan por su clave (`1-002`, `2-521`, `4-400`…).
- Copia a las filas nuevas las fórmulas de cada columna calculada (neto, percepciones, deducciones, exento/gravado, validadores).
- Recorre y amplía los totales (`SUBTOTAL`), el bloque de base gravable de ISN (`SUMIFS`), el autofiltro y los formatos condicionales.
- Si la nómina trae un **concepto que no existe** en el acumulado, agrega la columna en orden numérico dentro de su grupo, con ceros en los periodos anteriores, y lo avisa.
- Amplía el origen de las **tablas dinámicas** ligadas a esa pestaña y las marca para actualizarse al abrir el archivo en Excel.
- Descripción y Reg Pat se toman del historial del empleado (o de su centro de costo si es de nuevo ingreso); Departamento se toma de la nómina.
- Si el acumulado no tiene la columna `4000-TOTAL PROVISIONES`, la agrega antes de las provisiones como fórmula (suma de los conceptos 4-xxx) en todos los periodos.
- Verifica el cuadre contra el renglón Total de la nómina y el neto por empleado, y avisa si la nómina ya estaba cargada.

Quedan por capturar a mano los datos que no vienen en el reporte de nómina: Subsidio Causado, Num Prima Dom (número de domingos, del que depende el exento de la prima dominical), UUID e Importe timbrado.

## Publicación

Es un solo archivo estático (`index.html`); funciona con GitHub Pages o abriéndolo directamente en el navegador.

Creado por Jair Betancourt
