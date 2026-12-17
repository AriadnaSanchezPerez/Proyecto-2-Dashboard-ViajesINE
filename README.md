# Viajes de ocio de los residentes en España (2025)

Análisis exploratorio y dashboard en Google Sheets.

**Google Sheets:**(https://docs.google.com/spreadsheets/d/1tcARetIyTHT2h7HYqXv0UfL44CSzhSQPzHwocNLmA-Q/edit?usp=sharing)

Para usar los filtros: Archivo → Hacer una copia.

## Datos

- **Fuente:** INE, [Encuesta de Turismo de Residentes](https://www.ine.es/dyngs/INEbase/es/operacion.htm?c=Estadistica_C&cid=1254736176990&menu=resultados&secc=1254736195369&idp=1254735576863), microdatos de viajes de 2025.
- **Tamaño original:** 54.666 filas y 117 columnas. Están en la carpeta `datos`.
- **Datos analizados:** 27.386 viajes de ocio y 13 columnas.

Cada fila es un viaje de una persona encuestada. El INE da un factor que indica a cuántos viajes reales representa, y se usa para estimar los totales.

## Limpieza

1. Unir los 12 ficheros mensuales.
2. Quedarse con los viajes de ocio y las columnas necesarias.
3. Buscar duplicados: no hay.
4. Convertir los gastos de texto a número.
5. Cambiar los códigos del INE por nombres.
6. Dejar vacía la satisfacción en los 714 viajes sin respuesta.
7. Aplicar el factor del INE a las noches y al gasto.

## Análisis

- Se estiman 92,4 millones de viajes de ocio, con 4,6 noches y 418 € por persona de media.
- En la muestra, la media de gasto es 479 € y la mediana 309 €: unos pocos viajes caros suben la media.
- Agosto es el mes con más viajes (16,2 millones) y enero el que menos (4,4).
- Andalucía (17 %), Cataluña (14 %) y Comunitat Valenciana (11 %) son los destinos españoles más visitados.
- El 75 % de los viajes se hace en coche y el 15 % en avión.

## Dashboard

Tiene 4 indicadores, 3 gráficos (líneas, circular y barras), 2 tablas (por mes y por motivo) y 2 filtros: destino y motivo.

## Conclusiones

1. Los viajes se concentran en verano, sobre todo en agosto.
2. Se viaja principalmente por España y en coche.
3. Viajar al extranjero cuesta más: 1.014 € por viaje frente a 312 € en España.

**Limitación:** es una encuesta, así que las cifras son estimaciones.
