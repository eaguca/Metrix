# Metrix · Data Tank Medellín


**Encargo:** Metro

**Equipo:** Esteban Agudelo (@eaguca), Ana Sofía Castrillón (@anacaszapata), Sorleida Granda (@aleidagc), Jennyfer Vélez (andreitaavelez), Laura Vanesa Melo (laumelo-68).

**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
¿Cuántos pasajeros esperábamos en 2020 en todo el sistema del Metro de Medellín (suma de sus 14 líneas) y cuántos se perdieron por la pandemia?

## 💡 El hallazgo
Sin pandemia, el sistema habría movido unos **256 millones de pasajeros** entre enero y noviembre de 2020; en realidad movió unos **130 millones**. Se perdieron cerca de **126 millones de pasajeros (49 % de lo esperado)**.

![Nuestro gráfico](modelo/grafico_metro.png)

## 🤖 El modelo
- **Ruta:** 🌿 Brote (Python)
- **Qué predice:** los pasajeros que habría movido cada mes de 2020 todo el sistema (suma de todas las líneas) si no hubiera habido pandemia.
- **Con qué pistas:** la tendencia en el tiempo, un cambio de ritmo de crecimiento desde 2017 (cuando el sistema dejó de sumar líneas y se estancó) y el mes del año (temporada de vacaciones).
- **Qué tan bien funciona:** entrenado con 2011–2018, se equivoca en promedio **3,4 %** cada mes al predecir 2019. Un modelo más simple, sin el cambio de ritmo, se equivocaba 12,5 %.
- **Archivos:** [`modelo/brote_metro.ipynb`](modelo/brote_metro.ipynb)

## ✅ IA y verificación
- **Lo que hizo Claude:** nos ayudó a sumar las líneas mes a mes, detectó que diciembre de 2020 solo traía datos de la Línea A y lo excluyó, propuso el cambio de ritmo desde 2017 y escribió el código del modelo.
- **Lo que verificamos nosotros:** El total de pasajeros de 2019 de todo el sistema (283.392.713 según el cuaderno) comparado con una suma hecha a mano en el CSV, y que diciembre de 2020 solo tiene la Línea A.

## 📣 Nuestra recomendación
Usar la cifra esperada sin pandemia como punto de referencia para medir qué tan rápido se recupera el sistema, y publicar los datos completos de diciembre de 2020 para poder cerrar el año con cifras comparables.

## 🧠 Lo que aprendimos
Sumar todas las líneas exige cuidado: el sistema pasó de 6 a 14 líneas y un mes incompleto puede dar un total falso. Nuestra cifra cubre solo enero a noviembre de 2020 y es una estimación del modelo, no un dato oficial.

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
