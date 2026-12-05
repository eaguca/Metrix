# Modelo · Metrix

Esta carpeta contiene el modelo del equipo para responder: **¿cuántos pasajeros esperábamos en 2020 en todo el sistema del Metro de Medellín y cuántos se perdieron por la pandemia?**

## Archivos

| Archivo | Qué es |
|---|---|
| [`brote_metro.ipynb`](brote_metro.ipynb) | Cuaderno de Colab (ruta 🌿 Brote) con todo el análisis, de los datos al modelo. |
| `grafico_metro.png` | Gráfico principal: pasajeros esperados sin pandemia vs. reales en 2020. Lo genera el Paso 7 del cuaderno. |

## ¿Qué hace el modelo?

Predice los pasajeros que habría movido **cada mes** el sistema completo (suma de las 14 líneas) si no hubiera habido pandemia. La diferencia entre lo esperado y lo real son los **pasajeros perdidos**.

- **Datos:** [`datos/metro/metro_pasajeros_mensual.csv`](../datos/metro/metro_pasajeros_mensual.csv), una fila por mes y línea, de enero de 2011 a diciembre de 2020.
- **Tipo de modelo:** regresión lineal (`LinearRegression` de scikit-learn).
- **Pistas (variables):**
  - `t`: meses transcurridos desde enero de 2011 (tendencia).
  - `t_despues_cambio`: meses transcurridos desde 2017, y 0 antes (cambio de ritmo del crecimiento).
  - `mes_1` a `mes_12`: el mes del año como variables dummy (temporada).
- **Entrenamiento:** 2011–2018 para validar con 2019; luego 2011–2019 para predecir 2020.

## Resultados

| Medida | Valor |
|---|---|
| Error promedio al predecir 2019 (modelo con cambio de ritmo) | 3,4 % por mes |
| Error promedio al predecir 2019 (modelo simple, sin cambio de ritmo) | 12,5 % por mes |
| Pasajeros esperados en 2020 (enero a noviembre) | ≈ 256,1 millones |
| Pasajeros reales en 2020 (enero a noviembre) | ≈ 129,7 millones |
| Pasajeros perdidos | ≈ 126,4 millones (49 % de lo esperado) |

El total del sistema en 2019 fue de 283.392.713 pasajeros.

## Decisiones y límites

- **Diciembre de 2020 está excluido.** Ese mes solo trae datos de la Línea A; sumarlo daría un total incompleto. El cuaderno detecta los meses con menos líneas que antes y los quita. Por eso el resultado cubre solo enero a noviembre.
- **El sistema creció por líneas nuevas.** Pasó de 6 líneas en 2011 a 14 en 2017. Al sumar todas, el total crece a saltos, y una línea recta sobrestimaba 2019. Por eso el modelo incluye un cambio de ritmo desde 2017.
- **El año 2017 lo elegimos mirando los datos**, porque el gráfico muestra que el crecimiento se frena ahí. Se puede cambiar con la variable `ANIO_CAMBIO` del Paso 5.
- **Es una estimación, no un dato oficial.** Supone que, sin pandemia, el sistema habría seguido el ritmo de 2017–2019 (estancado).

## ¿Cómo reproducirlo?

1. Abre `brote_metro.ipynb` en Google Colab.
2. En el Paso 0, cambia `REPO` por `usuario/nombre-del-repo` de tu equipo. Si el repo es privado, usa el Plan B: sube el CSV a mano cuando el cuaderno lo pida.
3. Ejecuta las celdas en orden con **Shift + Enter**.
4. El Paso 7 guarda `grafico_metro.png`.

Librerías usadas: `pandas`, `matplotlib` y `scikit-learn`, que ya vienen instaladas en Colab.
