# Startup Medata · Pasajeros perdidos por la pandemia en el Metro de Medellín

Dashboard interactivo y modelo estadístico para medir cuántos pasajeros perdió el Metro de Medellín en 2020 y cuánto podría tardar en recuperarse.

## Pregunta principal

> **El Metro de Medellín quiere saber cuántos pasajeros "perdió" por la pandemia y cuánto le tomaría recuperarse. Para eso necesita un modelo que diga cuántos pasajeros habría tenido en 2020 si nada hubiera pasado.**

El análisis se centra en la **Línea A**, la que mueve más pasajeros, y se entrena solo con datos de 2011 a 2019.

## Preguntas de apoyo

1. **¿Cómo afectó la pandemia (2020) a cada tipo de transporte?** Se compara cada mes de 2020 con el mismo mes de 2019 para ver qué tipo cayó más y cuál se recuperó más rápido.
2. **¿Cómo evolucionó la demanda de las líneas entre 2011 y 2020?** Qué líneas crecen, cuáles se estancan y cuánto aportó cada línea nueva (Tranvía, Línea H, Cuencas) al total.
3. **¿Hay estacionalidad en el uso del sistema?** Qué meses tienen más pasajeros, si diciembre o enero bajan y si el patrón es igual en Metro que en Metrocable.

## Resultados principales

Con los datos de ejemplo incluidos (enero de 2011 a diciembre de 2020):

| Indicador | Valor |
|---|---|
| Pasajeros de la Línea A en 2019 | 165,7 M |
| Pasajeros de la Línea A en 2020 | 87,5 M |
| Abril de 2020 | 1,97 M (−84,7 % frente a abril de 2019) |
| Diferencia simple 2019 menos 2020 | 78,2 M |
| Estimado sin pandemia en 2020 (mejor modelo) | 158,0 M |
| **Pasajeros perdidos en 2020 (mejor modelo)** | **70,5 M (rango probable 60,4 a 81,3 M)** |

**Pregunta 1.** En abril de 2020 el sistema cayó 84 % frente a abril de 2019. Todos los tipos cayeron entre −78 % (Metrocable) y −85 % (Metro). En noviembre, Buses integrados iba mejor (−38 %) y Metrocable peor (−60 %).

**Pregunta 2.** El sistema creció 67 % entre 2011 y 2019. Las líneas nuevas movieron 51,7 M en 2019, el 18 % del total. El Metro (líneas A y B) tuvo su máximo en 2017 con 208,1 M y bajó 7,4 % hasta 2019.

**Pregunta 3.** Todos los tipos arrancan flojos en enero. El Metro y el Metrocable suben hacia diciembre. Metroplús, buses integrados y tranvía alcanzan su máximo en octubre. El patrón se parece entre Metro y Metrocable, con una correlación de 0,61, pero no es igual.

## Método

El modelo estima cuántos pasajeros habría tenido la Línea A cada mes de 2020 sin pandemia, en cinco pasos:

1. **Revisar los datos.** Se verifican los totales anuales y el mes de abril de 2020.
2. **Ver el patrón.** La serie tiene tendencia (creció hasta 2017 y bajó después) y estacionalidad (meses altos y bajos que se repiten).
3. **Elegir y validar el modelo.** Cada modelo se entrena con datos hasta 2018 y se le pide predecir 2019, un año ya conocido.
4. **Proyectar 2020.** Se entrena con 2011 a 2019, se proyecta 2020 y se calcula la pérdida frente al dato real, con un intervalo de 95 %.
5. **Estimar la recuperación.** Se mide qué parte de lo esperado se movió cada mes y se supone que esa proporción sube un número fijo de puntos porcentuales por mes hasta llegar a 100 %.

### Modelos comparados

| Modelo | Descripción | Error mensual medio en 2019 (MAPE) | Error del total de 2019 |
|---|---|---|---|
| A | Regresión del logaritmo con tendencia lineal y meses, datos 2011–2019 | 14,5 % | +14,4 % |
| **B** | **Igual, pero solo con los últimos años (2016–2019)** | **3,5 %** | **+3,1 %** |
| C | Repetir el último año, sin crecimiento | 4,9 % | +1,8 % |

El modelo A exagera el crecimiento porque la Línea A dejó de crecer después de 2017. El modelo B tiene el menor error mensual y es el que usa el dashboard por defecto. El dashboard permite cambiar de modelo y ver cómo cambia la pérdida: A da 104,1 M, B da 70,5 M y C da 78,2 M.

## Cómo usar el dashboard

1. Abre `dashboard/index.html` en el navegador, o publícalo con GitHub Pages.
2. En el panel **Tus datos**:
   - **Subir archivo CSV o Excel**, o arrastrarlo al panel. El dashboard recalcula todo con tus datos.
   - **Enlace de Google Sheets**: pega el enlace, descarga la hoja como CSV con el enlace que aparece y súbela. La página no puede leer Google Sheets directamente, y la hoja debe estar compartida como "Cualquier persona con el enlace".
3. Recorre los cinco pasos del modelo, cambia el modelo en el paso 3 y mueve el ritmo de recuperación en el paso 5.
4. Cambia el mes, la vista y el año en los gráficos de las tres preguntas.

### Formato del archivo

| Columna | Tipo | Descripción |
|---|---|---|
| `fecha` | fecha | Primer día del mes, por ejemplo `2011-01-01` |
| `anio` | entero | Año, de 2011 a 2020 |
| `mes` | entero | Mes, de 1 a 12 |
| `linea` | texto | Nombre de la línea, por ejemplo `Línea A`, `Cuenca 3`, `Tranvía de Ayacucho` |
| `tipo` | texto | `Metro`, `Metrocable`, `Metroplús`, `Buses integrados` o `Tranvía` |
| `pasajeros` | entero | Pasajeros de esa línea en ese mes |

Requisitos: la Línea A debe tener todos los meses de enero de 2011 a diciembre de 2020, y deben aparecer los cinco tipos de transporte con pasajeros en 2019 y 2020. Los separadores aceptados son coma o punto y coma.

## Estructura sugerida del repositorio

```
.
├── README.md
├── dashboard/
│   └── index.html        # dashboard interactivo (un solo archivo)
└── data/
    └── metro_pasajeros_mensual.csv
```

## Limitaciones

- Los datos terminan en diciembre de 2020. La recuperación es un escenario con un ritmo elegido por quien usa el dashboard, no una predicción.
- Diciembre de 2020 solo existe para la Línea A. Las demás líneas llegan hasta noviembre, así que las comparaciones por tipo usan enero a noviembre.
- El rango de la pérdida usa el error del propio modelo. No incluye cambios que el modelo no puede ver, como obras, huelgas o nuevas líneas.
- La Línea L (Arví) aparece con cero pasajeros de abril a junio de 2020, y varias líneas nuevas tienen ceros antes de abrir. Esos ceros se tratan como falta de servicio.
- La estacionalidad de Buses integrados y Tranvía usa solo 2 y 3 años completos, por lo que es menos estable que la de Metro y Metrocable.

## Tecnologías

HTML, CSS y JavaScript en un solo archivo. Gráficos con [Chart.js](https://www.chartjs.org/) 4.4.1. Lectura de Excel con [SheetJS](https://sheetjs.com/) 0.18.5, que se carga solo al subir un .xlsx. El modelo (regresión por mínimos cuadrados con variables de mes) corre en el navegador, sin servidor.

## Créditos

Hecho por **Startup Medata**.

## Licencia

Pendiente de definir. Si el repositorio es público, agrega un archivo `LICENSE` (por ejemplo MIT) antes de publicarlo.
