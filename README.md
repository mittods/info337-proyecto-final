# INFO337 · Proyecto final

**¿El logro de los modelos de IA en ítems de pruebas de Ingeniería de Software depende del tipo de ítem y de su nivel cognitivo?**

Análisis del informe final de Herramientas Estadísticas (Instituto de Informática, UACh, 2026). Autor: Martín Maza.

## Datos

`datos/correcciones.csv`: 7.920 filas, una por **corrección**: un juez (modelo de IA) corrigiendo la respuesta que dio un modelo a un ítem.
Diseño: 99 ítems × 4 modelos que responden × 5 intentos × 4 jueces. No incluye el texto de las preguntas ni de las respuestas.

| columna | qué es |
|---|---|
| `evaluacion_id`, `item_id` | prueba e ítem |
| `modelo`, `juez`, `repeticion` | modelo que responde, modelo que corrige, intento (1 a 5) |
| `respuesta_id` | ítem + modelo + intento (las 4 correcciones de una misma respuesta) |
| `puntaje`, `puntaje_max` | puntaje que dio el juez y puntaje máximo del ítem |
| `logro` | puntaje / puntaje_max |
| `completo` | 1 si el juez dio el puntaje máximo (variable respuesta) |
| `autojuicio` | 1 si el juez es el mismo modelo que respondió |
| `tipo`, `cerrado` | tipo de ítem; cerrado = verdadero/falso o alternativas |
| `anderson`, `nivel`, `nivel_alto` | nivel de Anderson, como número (1 Recordar … 6 Crear) y agrupado (Aplicar o más) |
| `swebok_area` | área de SWEBOK (no se usa en el análisis) |

Los datos salen de la base del prototipo del sistema de la tesis (no incluida). De cada respuesta y corrección se tomó la última versión, se dejaron los cuatro modelos que responden y corrigen todo, y se excluyeron 6 ítems (Tabla III del informe).

## Notebooks (R)

| notebook | sección del informe |
|---|---|
| `1_exploratorio.ipynb` | Análisis exploratorio, pasos 1 a 6 (Shapiro-Wilk, Levene, χ², correlación, VIF) |
| `2_modelo_mixto.ipynb` | Modelo mixto M, comparación de modelos (LRT y AIC), H1, H2, S1, S2, S3 y supuestos |
| `3_comprobaciones.ipynb` | Comprobaciones: efecto aleatorio por respuesta y respuesta como unidad |

Los notebooks se guardaron con sus resultados. Para correrlos de nuevo, desde esta carpeta:

```r
install.packages(c("lme4", "car", "MASS", "IRkernel"))
IRkernel::installspec()
```

y después `jupyter notebook`. Se usó R 4.6.2 y lme4 2.1.0. La celda de intervalos de S2 (notebook 2) demora unos 4 minutos.
