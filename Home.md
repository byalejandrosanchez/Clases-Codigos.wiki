# Ejemplo de análisis descriptivo para el Wiki

## Cómo redactar una publicación en GitHub Wiki

La wiki de GitHub utiliza sintaxis Markdown para que el contenido sea legible. Para crear un título de nivel 1, escriba un `#` antes del texto; para subtítulos utilice `##`, `###`, etc. El número de almohadillas determina la jerarquía del encabezado.

Para insertar bloques de código, rodee su código con tres acentos invertidos (```). GitHub recomienda dejar una línea en blanco antes y después del bloque para que el formato sea más claro. También puede especificar el lenguaje (por ejemplo `r`) después de los acentos para activar el resaltado de sintaxis.

## Base de datos de ejemplo

Trabajaremos con una base de datos simulada de **20 sujetos** con una variable de grupo (A/B) y cuatro variables numéricas: **Edad**, **Peso**, **Altura** y **Puntaje**. Puede descargar el archivo adjunto `dataset_ejemplo_20sujetos.csv` e importarlo con el siguiente código:

```r
# Cargar los datos desde un archivo CSV (ajuste la ruta según corresponda)
df <- read.csv("dataset_ejemplo_20sujetos.csv")

# Visualizar las primeras filas para comprobar la estructura
head(df)
```

## Estadísticos descriptivos por grupo

Para obtener el **promedio** y la **desviación estándar** por grupo se puede usar la función `aggregate()` de R. Esta función agrupa las observaciones según una o más variables y aplica una función de agregación (por ejemplo, `mean` o `sd`). El siguiente código calcula los estadísticos por grupo para todas las variables numéricas:

```r
# Calcular el promedio por grupo
media_por_grupo <- aggregate(df[, c("Edad", "Peso", "Altura", "Puntaje")],
                             by = list(Grupo = df$Grupo),
                             FUN = mean)

# Calcular la desviación estándar por grupo
sd_por_grupo <- aggregate(df[, c("Edad", "Peso", "Altura", "Puntaje")],
                          by = list(Grupo = df$Grupo),
                          FUN = sd)

media_por_grupo
sd_por_grupo
```

## Aplicación de la función `by()`

Otra alternativa en R es la función `by()`. Esta función aplica una función a subconjuntos del objeto dividido por factores. Su sintaxis general es `by(data, INDICES, FUN)`. Por ejemplo, para calcular la media de la edad por grupo:

```r
# Calcular la media de Edad por grupo usando by()
by(df$Edad, df$Grupo, mean)
```

La función divide la variable `Edad` según la columna `Grupo` y aplica `mean` a cada subconjunto.

## Visualización con ggplot2

Para representar gráficamente las diferencias entre grupos se puede usar el paquete `ggplot2`. A continuación se muestra cómo construir un gráfico de barras con las medias de la variable **Puntaje** y barras de error ±1 desviación estándar:

```r
library(dplyr)
library(ggplot2)

# Calcular media y desviación estándar de Puntaje por grupo
resumen <- df %>%
  group_by(Grupo) %>%
  summarise(media = mean(Puntaje),
            desviacion = sd(Puntaje))

# Crear gráfico de barras con barras de error
ggplot(resumen, aes(x = Grupo, y = media, fill = Grupo)) +
  geom_col() +
  geom_errorbar(aes(ymin = media - desviacion, ymax = media + desviacion), width = 0.2) +
  labs(title = "Promedio y desviación estándar del puntaje por grupo",
       x = "Grupo",
       y = "Puntaje") +
  theme_minimal()
```

## Conclusiones y recomendaciones

Al redactar una entrada en la wiki:

1. Empiece con un título (`#`) que indique el tema del análisis.
2. Explique brevemente el propósito del análisis y describa la base de datos utilizada.
3. Inserte el código de R entre bloques de acentos invertidos para que el formato sea correcto y utilice etiquetas de idioma para el resaltado de sintaxis.
4. Presente tablas o resultados numéricos usando funciones como `aggregate()`, `by()` o paquetes como `dplyr` y `mosaic`.
5. Agregue visualizaciones creadas con `ggplot2` para mejorar la comprensión de los datos.

Siguiendo estas pautas, sus estudiantes podrán compartir sus códigos y análisis de manera estructurada y clara en la wiki.