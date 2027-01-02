# Metrix · Data Tank Medellín

**Encargo:** Metro  
**Equipo:** Esteban Agudelo (@eaguca), Ana Sofía Castrillón (@anacaszapata), Sorleida Granda (@aleidagc), Jennyfer Vélez (andreitaavelez), Laura Vanesa Melo (laumelo-68)  
**Coordinación:** Esteban Agudelo  
**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## Pregunta

¿Cuántos pasajeros habría movido en 2020 el sistema del Metro de Medellín —las 14 líneas— y cuántos se perdieron por la pandemia?

## Hallazgo

Sin pandemia, el sistema habría movido unos **256 millones de pasajeros** entre enero y noviembre de 2020; en realidad movió unos **130 millones**. La diferencia es de cerca de **126 millones de pasajeros**, el **49 % de lo esperado**.

![Pasajeros esperados sin pandemia frente a pasajeros reales, enero a noviembre de 2020; el área sombreada marca los pasajeros perdidos](modelo/grafico_metro.png)

## Modelo

- **Ruta:** Brote (Python).
- **Qué predice:** los pasajeros mensuales de todo el sistema en 2020 si no hubiera habido pandemia.
- **Variables:** tendencia en el tiempo, cambio de ritmo de crecimiento desde 2017 —cuando el sistema dejó de sumar líneas y se estancó— y mes del año (temporada de vacaciones).
- **Desempeño:** entrenado con datos de 2011 a 2018, tuvo **3,4 %** de error medio mensual al predecir 2019. Un modelo más simple, sin el cambio de ritmo, tuvo 12,5 %.
- **Archivo:** [`modelo/brote_metro.ipynb`](modelo/brote_metro.ipynb).

## Uso de IA y verificación

Claude ayudó a sumar las líneas mes a mes, detectó que diciembre de 2020 solo traía datos de la Línea A y lo excluyó, propuso el cambio de ritmo desde 2017 y escribió el código del modelo.

El equipo verificó el total de pasajeros de 2019 de todo el sistema (283.392.713 en el cuaderno) contra una suma hecha a mano en el CSV, y comprobó que diciembre de 2020 solo tiene la Línea A.

## Recomendación

Usar la cifra esperada sin pandemia como referencia para medir qué tan rápido se recupera el sistema. Para cerrar 2020 con cifras comparables, conviene publicar los datos completos de diciembre de 2020.

## Límites

La suma de líneas requiere cuidado: el sistema pasó de 6 a 14 líneas y un mes incompleto puede producir un total falso. La cifra cubre solo enero a noviembre de 2020 y es una estimación del modelo, no un dato oficial.

---

**Datos:** fuentes y licencias en [`datos/README.md`](datos/README.md).
