# Precio y calidad del whisky escocés

Proyecto final de Estadística Avanzada.

* Galindo Espinosa Ana Lilia
* Herrera Moreno Sayuri

## Pregunta de investigación

¿Qué características del whisky están asociadas con su precio y calidad percibida, y qué modelos estadísticos permiten representar y predecir mejor estas relaciones?

**Objetivo:** analizar las características asociadas con el precio y la valoración del whisky mediante regresión lineal, no lineal y con regularización, y comparar los modelos con validación cruzada en R.

## Datos

`scotch_review.csv`: 2,247 reseñas de whisky escocés de *Whisky Advocate*. Cada reseña incluye el nombre de la botella, la categoría, el puntaje del crítico (0-100), el precio en USD y la descripción de la cata.

| Respuesta | Variable |
|---|---|
| Precio | `log(precio)` |
| Calidad percibida | `review.point` |

**Preprocesamiento:** se convierte el precio a número y se quitan 6 precios por set o por litro. Del nombre se extraen la edad, el ABV y el año de destilación, además de indicadores de botella sin edad declarada, embotellador independiente y barrica única. De la descripción se crean 16 indicadores de notas de sabor. Las categorías de whisky de grano se agrupan en una sola. El resultado está en `scotch_limpio.csv` (2,239 reseñas).

## Métodos

| Método | Para qué |
|---|---|
| Regresión polinómica y spline cúbico | Ver si la relación con la edad es no lineal |
| Selección del mejor subconjunto (Cp, BIC, R² ajustado, CV) | Ver qué variables importan |
| OLS, ridge, lasso, lasso adaptativo, garrote no negativo, lasso + spline | Comparar la capacidad predictiva |

Todos los modelos se evalúan con el MSE de validación cruzada de 10 particiones. Las particiones son las mismas para todos y λ se elige con validación cruzada anidada.

## Resultados

| Modelo | R² CV precio | R² CV puntaje |
|---|---|---|
| **Lasso + spline de edad** | **0.51** | **0.24** |
| OLS / ridge / lasso / lasso adaptativo | 0.50 | 0.24 |
| Garrote no negativo | 0.42 | 0.23 |

* **Precio:** la edad es el factor principal y su efecto no es lineal. Frente a un whisky de 12 años, uno de 18 cuesta ~76% más, uno de 25 ~173% más y uno de 40 ~800% más. Declarar el año de destilación (vintage) se asocia con un precio +49% mayor. Los blends son 30–39% más baratos que un single malt, y cada punto del crítico suma +5.8% al precio.
* **Puntaje:** sube con el precio y con las notas de humo, miel, especias, marítimo y fruta seca. La edad lo mejora hasta ~30 años y después deja de subir.
* **Modelos:** lo que más mejora la predicción es modelar la no linealidad de la edad. Con muchas más observaciones que variables, OLS, ridge y lasso predicen casi igual. El lasso con spline le gana a OLS en 9 de 10 particiones para el precio (p = 0.004).
* El precio se predice mucho mejor que la calidad percibida: las características de la botella explican la mitad de la variación del precio, pero solo una cuarta parte de la del puntaje.

## Cómo ejecutarlo

Abrir `Proyecto_final.ipynb` con un kernel de R. Ejecutarlo completo tarda unos 2 minutos.

```r
install.packages(c("tidyverse", "corrplot", "glmnet", "boot", "leaps", "nnGarrote"))
```

## Archivos

| Archivo | Contenido |
|---|---|
| `Proyecto_final.ipynb` | Exploración, preprocesamiento, modelos y conclusiones |
| `scotch_review.csv` | Datos originales |
| `scotch_limpio.csv` | Datos limpios que genera el notebook |
