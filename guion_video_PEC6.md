# Guion del vídeo – PEC6, pregunta 3

Duración máxima: **1 minuto**. Ten el Rmd ya ejecutado y la cámara visible todo el tiempo.

## Texto para leer

**[En pantalla: apartado 3a, los cuatro gráficos]**

Hola, soy Garnik Mikayelyan. Quiero ver qué se ajusta mejor a una recta en el tiempo: las descargas, D1, o su logaritmo, D2.

Con *lm* calculo las rectas y con *summary*, el R cuadrado: 0,73 para D1 y 0,99 para D2. Además, los residuos de D1 forman una U, y los de D2 no muestran estructura. Por eso elijo D2.

**[En pantalla: apartado 3b, coeficientes]**

La recta es D2 igual a 2,31 más 0,075 t. Con *exp* deshago el logaritmo: *a* equivale a unas 10 descargas iniciales, y *b*, a un crecimiento del 7,8 % diario.

**[En pantalla: apartado 3c, curva exponencial]**

Por tanto, las descargas son *e* elevado a esa recta. Para el día 70 salen 1937, muy cerca de las 1940 reales.

## Chuleta (no se lee)

| Apartado | Funciones | Dato clave |
|---|---|---|
| 3a | `lm()`, `summary()`, `residuals()`, `plot()` | R² = 0,7320 (D1) y 0,9940 (D2) |
| 3b | `coef()`, `exp()` | D2 = 2,3117 + 0,0751·t; e^a = 10,09; e^b = 1,078 |
| 3c | `exp()`, `predict()`, `curve()` | D1 = e^(2,3117 + 0,0751·t); t = 70 → 1937 |

El 1937 sale con los coeficientes sin redondear. Con 2,31 y 0,075 daría unas 1920.
