# Base de conocimiento de estadística — PTM6601
## Material de los cursos 1 a 14

**Fuente principal:** presentaciones del curso PTM6601, *Sciences vétérinaires*, impartido por Juan Carlos Arango Sabogal, DMV, PhD.  
**Finalidad de este documento:** proporcionar conocimiento temático al agente de Microsoft Copilot. Este documento contiene conceptos, definiciones, métodos, fórmulas, condiciones y criterios de interpretación. No contiene instrucciones operativas sobre cómo debe comportarse el agente.

---

# 1. Fundamentos de estadística y conceptos básicos

## 1.1. ¿Para qué sirve la estadística?

La estadística permite describir la variabilidad observada en una población o muestra y determinar si los patrones observados son compatibles con la variabilidad que se esperaría por azar. En ciencias veterinarias y de la salud animal se utiliza para describir fenómenos, comparar grupos, estudiar asociaciones, evaluar intervenciones y apoyar la lectura crítica de publicaciones científicas.

Los individuos no presentan siempre los mismos valores. La variación puede deberse a factores propios del individuo, factores ambientales, diferencias de medición y variabilidad aleatoria. El análisis estadístico ayuda a distinguir patrones de la variación esperada.

El curso pone el énfasis en comprender los principios de los métodos estadísticos, sus condiciones de aplicación y la interpretación de los resultados. No es principalmente un curso de matemáticas ni un curso de programación en R.

## 1.2. Población y muestra

- **Población:** conjunto completo de individuos u observaciones al que se refiere la pregunta de investigación. Debe definirse de manera precisa, con criterios que permitan identificar qué individuos pertenecen a ella.
- **Muestra (échantillon):** subconjunto de la población del que realmente se obtienen datos.
- **Muestreo (échantillonnage):** proceso mediante el cual se seleccionan los individuos de la muestra.
- **Representatividad:** una muestra debe reflejar razonablemente las características de la población a la que se desea generalizar. La forma de seleccionar la muestra y su tamaño influyen en la calidad de la inferencia.

La descripción de una muestra no equivale automáticamente a describir con exactitud toda la población. La inferencia estadística utiliza los datos muestrales para estimar características de la población, considerando la incertidumbre debida al muestreo.

## 1.3. Parámetro y estadístico

- **Parámetro:** característica numérica de una población. Suele representarse con letras griegas, por ejemplo, media poblacional μ, desviación estándar poblacional σ, varianza poblacional σ² y proporción poblacional π o p.
- **Estadístico:** característica calculada a partir de una muestra. Ejemplos: media muestral x̄, desviación estándar muestral s, varianza muestral s² y proporción muestral p̂.

Un estadístico cambia de una muestra a otra. Esa fluctuación es una de las fuentes de incertidumbre que estudia la inferencia estadística.

## 1.4. Variables y su clasificación

Una variable es una característica que puede tomar diferentes valores entre individuos u observaciones.

### Según su función en el estudio
- **Variable dependiente, respuesta o Y:** representa el fenómeno o resultado de interés, por ejemplo, número de úlceras, presencia de enfermedad o producción de leche.
- **Variable independiente, explicativa o covariable (X1, X2, X3…):** variable que se utiliza para explicar o predecir la variable respuesta, por ejemplo, edad, dosis de un medicamento o grupo de tratamiento.

La hipótesis de investigación suele plantear que la variable respuesta depende o se relaciona con una o más variables explicativas. La clasificación depende de la pregunta y de los objetivos del estudio.

### Según su naturaleza
1. **Cuantitativa (numérica):**
   - **Continua:** puede tomar cualquier valor dentro de un intervalo, según la precisión de medición. Ejemplos: peso, temperatura, concentración sanguínea.
   - **Discreta:** toma valores numéricos separados, habitualmente enteros. Ejemplo: número de animales afectados.
2. **Cualitativa (categórica):**
   - **Nominal:** categorías sin orden inherente. Puede ser binaria (dos categorías) o tener más de dos categorías. Ejemplos: sexo registrado, tipo de tratamiento, grupo sanguíneo.
   - **Ordinal:** categorías que tienen un orden, pero en las que la distancia entre categorías no necesariamente es conocida o constante. Ejemplo: clasificación clínica por grados.

No se debe tratar una variable ordinal como si fuera cuantitativa sin justificar que las distancias entre sus categorías tienen significado. En particular, calcular una media de categorías ordinales puede ser inadecuado si no se conoce la distancia entre rangos.

---

# 2. Estadística descriptiva

La estadística descriptiva resume y presenta los datos observados. La elección de las medidas debe considerar la naturaleza de la variable y la forma de su distribución.

## 2.1. Medidas de posición y de dispersión

- **Posición:** indican dónde se sitúan los valores. Incluyen media, mediana, moda, cuartiles y percentiles.
- **Dispersión:** indican cuánto varían los valores. Incluyen rango, rango intercuartílico, varianza, desviación estándar y coeficiente de variación.

## 2.2. Medidas de tendencia central

### Media aritmética
La media es la suma de los valores dividida por el número de observaciones.

- Población: μ = Σxi / N.
- Muestra: x̄ = Σxi / n.

La media utiliza todos los valores, pero es sensible a observaciones extremas y a distribuciones asimétricas. No debe calcularse mecánicamente para variables ordinales cuando no se conoce la distancia entre categorías.

### Media geométrica
La media geométrica se utiliza para datos positivos con comportamiento multiplicativo o distribuciones que se analizan en escala logarítmica. Se calcula como la raíz n-ésima del producto de las observaciones. También puede expresarse como la exponencial de la media de los logaritmos:
GM = exp[Σ ln(xi) / n].
Solo tiene sentido para valores positivos.

### Mediana
Es el valor que ocupa la posición central cuando las observaciones se ordenan. Si hay un número par de observaciones, se calcula como el promedio de los dos valores centrales. Es menos sensible que la media a valores extremos y suele ser apropiada para distribuciones asimétricas.

### Moda
Es el valor o categoría más frecuente. Es especialmente útil para variables categóricas. En variables cuantitativas agrupadas, la clase modal depende de los intervalos elegidos. Puede haber más de una moda, por ejemplo, una distribución bimodal.

## 2.3. Cuartiles, percentiles y resumen de cinco números

- Q1: percentil 25.
- Q2: percentil 50, equivalente a la mediana.
- Q3: percentil 75.
- El **rango intercuartílico (EIQ o IQR)** es Q3 − Q1.
- El **resumen de cinco números** es: mínimo, Q1, mediana, Q3 y máximo.

Estos valores permiten describir la posición y dispersión de una variable cuantitativa y son la base del diagrama de caja.

## 2.4. Varianza y desviación estándar

La varianza resume las diferencias cuadráticas entre las observaciones y la media.

- Varianza poblacional: σ² = Σ(xi − μ)² / N.
- Varianza muestral: s² = Σ(xi − x̄)² / (n − 1).

En la muestra se utiliza n − 1 como corrección para estimar la varianza poblacional. La desviación estándar es la raíz cuadrada de la varianza y se expresa en las mismas unidades que la variable.

La desviación estándar describe la dispersión de las observaciones alrededor de la media. No debe confundirse con el error estándar, que describe la variabilidad de un estadístico entre muestras.

## 2.5. Rango y coeficiente de variación

- **Rango:** máximo − mínimo. Es sencillo, pero depende únicamente de los dos valores extremos.
- **Coeficiente de variación (CV):** desviación estándar dividida por la media, habitualmente multiplicada por 100 %. Permite expresar la dispersión relativa y comparar variables con escalas o unidades diferentes cuando su uso es apropiado. No es adecuado cuando la media es cero o está muy cerca de cero, y requiere cautela con escalas cuyo cero no es significativo.

## 2.6. Elegir cómo resumir los datos

Criterios generales de las presentaciones:

| Tipo de variable / distribución | Resumen habitual |
|---|---|
| Cualitativa nominal | Frecuencia y porcentaje por categoría: n (%) |
| Cualitativa ordinal | n (%) por categoría; mediana puede ser útil |
| Cualitativa binaria | n (%) o proporción |
| Cuantitativa aproximadamente simétrica | Media y desviación estándar |
| Cuantitativa asimétrica | Mediana y Q1–Q3 o EIQ |

Antes de elegir el resumen de una variable cuantitativa, se debe examinar su distribución. Comparar media y mediana puede dar indicios sobre asimetría, pero no reemplaza la inspección gráfica.

---

# 3. Organización y visualización de datos

## 3.1. Estructura de una base de datos

Una base de datos preparada para análisis suele organizarse en formato rectangular:

- Cada fila representa una unidad de observación o individuo.
- Cada columna representa una variable.
- Cada celda contiene el valor de una variable para una observación.
- Debe existir una identificación clara de los individuos o unidades, cuando corresponda.

Los datos pueden almacenarse en formatos como Excel, CSV, texto o formatos estadísticos. La estructura debe permitir identificar variables, observaciones, unidades, categorías y valores faltantes.

Antes de analizar, revisar que:
- Los nombres de variables sean claros y no ambiguos.
- Cada columna contenga una sola variable.
- Las unidades sean coherentes.
- Las categorías estén codificadas consistentemente.
- No existan duplicaciones involuntarias, errores tipográficos ni valores imposibles.
- Los valores faltantes estén identificados de forma explícita.
- Los datos no estén mezclados con títulos, subtotales o comentarios dentro de la tabla.

## 3.2. Inspección y descripción inicial

La organización incluye ordenar datos, revisar rangos y frecuencias, agrupar valores en clases cuando sea útil y detectar errores. El agrupamiento de una variable cuantitativa en intervalos facilita la presentación de una distribución, pero implica pérdida de información: los valores originales dejan de estar disponibles en su forma exacta.

La elección de intervalos puede modificar la apariencia de un histograma y la clase modal. Por ello, los intervalos deben ser razonables, interpretables y adecuados al objetivo.

## 3.3. Transformación de variables

Las transformaciones pueden utilizarse para cambiar la escala, facilitar la visualización, aproximar una distribución a una forma más adecuada para un método o estabilizar varianzas.

- **Transformación lineal:** cambia la escala mediante una operación lineal; puede cambiar la media y la desviación estándar, pero conserva la forma relativa de la distribución salvo cambios de escala y origen.
- **Transformaciones no lineales:** por ejemplo, logaritmo o raíz cuadrada. Pueden cambiar la forma de la distribución, la relación entre variables y la interpretación de las medidas.

Una transformación no es una solución automática. Se debe explicar qué variable fue transformada, por qué, y en qué escala se interpretan los resultados. Si se analiza el logaritmo de una variable, los coeficientes y estimaciones corresponden a esa escala transformada y deben interpretarse con cuidado.

## 3.4. Tablas y gráficos

La presentación debe facilitar la comprensión sin ocultar información relevante.

- Las **tablas** son útiles para presentar valores exactos, frecuencias y resultados detallados.
- Los **gráficos** permiten reconocer patrones, tendencias, dispersión, asimetría, valores extremos y diferencias entre grupos.
- Los **estadísticos resumen** condensan los datos en medidas numéricas.

El tipo de gráfico depende de la naturaleza de la variable:
- Variables cualitativas: tablas de frecuencias y gráficos de barras.
- Variables cuantitativas: histogramas, diagramas de caja y gráficos de puntos, según el objetivo.
- Dos variables cuantitativas: diagrama de dispersión (nuage de points / scatter plot).
- Datos ordenados en el tiempo: gráficos que permitan observar la evolución temporal.

No se debe elegir un gráfico solo por su apariencia. Debe representar correctamente la variable, las unidades, los grupos y la escala.

---

# 4. Leyes de distribución y probabilidad

## 4.1. Distribución observada y distribución teórica

Una **distribución** describe los valores que toma una variable y la frecuencia o probabilidad con la que se observan.

- **Distribución empírica u observada:** describe lo que realmente se observó en una muestra.
- **Distribución de probabilidad:** modelo teórico que asocia probabilidades a los valores posibles de una variable.

La inferencia utiliza modelos de probabilidad para evaluar qué tan compatibles son los resultados observados con determinadas hipótesis o parámetros poblacionales.

## 4.2. Probabilidad

La probabilidad cuantifica la posibilidad de que ocurra un evento y toma valores entre 0 y 1:
- 0: evento imposible.
- 1: evento seguro.
- Un valor intermedio representa el grado de posibilidad.

Por ejemplo, si P(enfermo) = 0,20, un animal seleccionado al azar de esa población tiene una probabilidad del 20 % de estar enfermo.

El azar produce variabilidad de una muestra a otra. Dos muestras de la misma población no necesariamente presentan exactamente las mismas medias, proporciones o desviaciones estándar.

## 4.3. Familias de distribuciones

Las presentaciones distinguen, de manera general, distribuciones para variables cuantitativas y distribuciones para variables cualitativas o conteos.

Ejemplos:
- Cuantitativas: normal, log-normal, uniforme, t de Student, chi-cuadrado y otras.
- Cualitativas o conteos: Bernoulli, binomial, multinomial, Poisson y otras.

La distribución apropiada depende de la naturaleza de la variable y del proceso que genera los datos.

## 4.4. Distribución normal

La distribución normal es continua, simétrica y tiene forma de campana. Se caracteriza por:
- Media μ, que determina el centro.
- Desviación estándar σ, que determina la dispersión.
- Media, mediana y moda coinciden en una distribución normal ideal.
- La curva es simétrica alrededor de la media.
- El área total bajo la curva es 1.

La normal se utiliza como modelo para variables cuantitativas que presentan una distribución aproximadamente simétrica y unimodal. Ejemplos discutidos en el contexto del curso incluyen peso, talla, temperatura, precipitación, producción lechera y ganancia media diaria, siempre que los datos observados sean compatibles con ese modelo.

## 4.5. Normal estándar y puntuación Z

La normal estándar tiene media 0 y desviación estándar 1. Una observación x de una distribución normal con media μ y desviación estándar σ se estandariza mediante:

Z = (x − μ) / σ.

La puntuación Z expresa cuántas desviaciones estándar se encuentra una observación por encima o por debajo de la media. Las tablas Z o el software permiten obtener probabilidades y áreas bajo la curva.

En una normal estándar:
- Aproximadamente 68 % de los valores se encuentra entre −1 y +1 desviación estándar.
- Aproximadamente 95 % se encuentra entre −1,96 y +1,96.
- Aproximadamente 99,7 % se encuentra entre −3 y +3.

El área bajo la curva entre dos valores representa la probabilidad de observar un valor dentro de ese intervalo, bajo el modelo.

## 4.6. Distribución t de Student

La distribución t se utiliza en inferencia sobre medias cuando la desviación estándar poblacional no se conoce y se estima a partir de la muestra, bajo las condiciones correspondientes. Tiene colas más pesadas que la normal estándar. A medida que aumentan los grados de libertad, la distribución t se aproxima a la normal.

Los grados de libertad dependen del diseño y del procedimiento. En el test t para dos muestras independientes con varianzas iguales, por ejemplo, son n1 + n2 − 2.

## 4.7. Otras distribuciones importantes

- **Bernoulli:** una observación con dos resultados posibles, por ejemplo, enfermo/no enfermo.
- **Binomial:** número de éxitos en un número fijo de ensayos, bajo condiciones como probabilidad constante e independencia.
- **Multinomial:** conteos distribuidos entre más de dos categorías.
- **Poisson:** modelo de conteos de eventos en un intervalo de tiempo o espacio, bajo sus supuestos.
- **Chi-cuadrado (χ²):** distribución utilizada, entre otras aplicaciones, en pruebas de asociación de variables categóricas y en procedimientos relacionados con varianzas.

No debe suponerse una distribución únicamente por el nombre de la variable: hay que considerar cómo se obtuvieron los datos y examinar su comportamiento.

---

# 5. Estadística inferencial e intervalos de confianza

## 5.1. ¿Qué es la inferencia?

La inferencia estadística utiliza una muestra para estimar o evaluar características de la población. La inferencia debe considerar las fuentes de variación, especialmente la variabilidad del muestreo.

Dos enfoques centrales del curso son:
1. Estimación mediante intervalos de confianza.
2. Pruebas de hipótesis estadísticas.

## 5.2. Distribución de muestreo

La distribución de muestreo de un estadístico es la distribución que tendría ese estadístico si se extrajeran repetidamente muchas muestras de la misma población, bajo el mismo procedimiento de muestreo.

Ejemplo conceptual: seleccionar muchas muestras de 50 vacas, calcular la producción media de cada muestra y representar todas esas medias en un histograma. La distribución de esas medias es la distribución de muestreo de la media.

Aunque normalmente se dispone de una sola muestra, el concepto permite cuantificar la variabilidad esperada del estimador.

## 5.3. Desviación estándar y error estándar

- **Desviación estándar (écart-type):** describe la dispersión de las observaciones individuales dentro de una muestra o población.
- **Error estándar (erreur-type):** describe la variabilidad de un estadístico entre muestras repetidas.

Para la media, cuando se estima con una muestra de tamaño n:
SE(x̄) = s / √n.

A mayor tamaño de muestra, menor suele ser el error estándar, manteniendo lo demás constante. El error estándar no describe la dispersión de los individuos; describe la precisión del estimador.

Para una proporción, el error estándar estimado se expresa habitualmente como:
SE(p̂) = √[p̂(1 − p̂) / n].

## 5.4. Teorema central del límite

El teorema central del límite explica que, bajo condiciones generales, la distribución de muestreo de la media se aproxima a una distribución normal cuando el tamaño de muestra es suficientemente grande, incluso si la distribución original de los datos no es normal. La calidad de la aproximación depende de la distribución de origen y del tamaño muestral.

Este teorema se refiere a la distribución de muestreo del estadístico, no significa que los datos individuales necesariamente se vuelvan normales.

## 5.5. Intervalo de confianza del 95 %

Un intervalo de confianza proporciona un rango de valores plausibles para un parámetro poblacional, a partir de una estimación muestral y su incertidumbre.

El nivel del 95 % es convencional; pueden utilizarse otros niveles. Un IC del 95 % corresponde a α = 0,05.

Interpretación frecuentista correcta: si se repitiera muchas veces el procedimiento de muestreo y se construyera un intervalo de la misma manera, aproximadamente el 95 % de esos intervalos contendría el verdadero parámetro. No significa que, una vez calculado un intervalo particular, exista un 95 % de probabilidad de que el parámetro fijo esté dentro de él.

### IC de una media
En el caso habitual en que σ poblacional es desconocida:
IC 95 % = x̄ ± t crítico × SE(x̄)
donde SE(x̄) = s / √n y el valor crítico t depende de los grados de libertad y del nivel de confianza.

### IC de una proporción
Una aproximación habitual es:
IC 95 % ≈ p̂ ± 1,96 × √[p̂(1 − p̂) / n].
La aproximación normal requiere condiciones de tamaño adecuadas; el curso también destaca la necesidad de revisar las condiciones para proporciones. No se debe utilizar una aproximación sin comprobar que es apropiada.

## 5.6. Precisión del intervalo

La amplitud del intervalo depende de:
- El tamaño de la muestra.
- La variabilidad de los datos.
- El nivel de confianza elegido.
- El método estadístico y sus condiciones.

En general, aumentar n reduce el error estándar y estrecha el intervalo. Una mayor variabilidad aumenta el error estándar y ensancha el intervalo. Un nivel de confianza más alto produce un intervalo más amplio.

## 5.7. Intervalo de confianza y valor P

- El **intervalo de confianza** informa sobre la magnitud y precisión de una estimación y presenta un rango de valores compatibles con los datos bajo el procedimiento utilizado.
- El **valor P** evalúa qué tan incompatibles serían los datos observados (o resultados más extremos) con una hipótesis nula especificada, suponiendo que esta sea cierta.

Ambos aportan información distinta y complementaria. No debe interpretarse el valor P como la probabilidad de que H0 sea verdadera ni como una medida directa del tamaño o importancia del efecto.

---

# 6. Pruebas de hipótesis estadísticas

## 6.1. Objetivo de un test estadístico

Un test estadístico evalúa si los datos observados son compatibles con una hipótesis nula, teniendo en cuenta la variabilidad esperada por muestreo. Se utiliza, por ejemplo, para comparar una media observada con un valor de referencia o para comparar grupos.

## 6.2. Hipótesis nula y alternativa

- **Hipótesis nula (H0):** representa la ausencia de diferencia, asociación o efecto definido por la pregunta estadística.
- **Hipótesis alternativa (HA o H1):** representa la diferencia, asociación o efecto que se considera frente a H0.

Ejemplo de una media frente a un valor de referencia μ0:
- Bilateral: H0: μ = μ0; HA: μ ≠ μ0.
- Unilateral superior: H0: μ ≤ μ0 (o formulación puntual μ = μ0 para el cálculo); HA: μ > μ0.
- Unilateral inferior: H0: μ ≥ μ0; HA: μ < μ0.

La dirección de un test unilateral debe justificarse científicamente y definirse antes de observar los resultados. El curso señala que los tests unilaterales son menos frecuentes.

## 6.3. Valor P

El valor P es la probabilidad, suponiendo que H0 sea cierta, de obtener un resultado tan extremo o más extremo que el observado, de acuerdo con el test elegido.

- Si P ≤ α, se rechaza H0 al nivel de significación α.
- Si P > α, no se rechaza H0.

No rechazar H0 no demuestra que H0 sea verdadera. Puede existir evidencia insuficiente, por ejemplo, debido a una muestra pequeña o a una estimación imprecisa.

Un valor P pequeño indica incompatibilidad de los datos con H0; no cuantifica por sí solo la importancia clínica o biológica de la diferencia.

## 6.4. Nivel de significación y errores

El nivel α es el riesgo de error tipo I que se acepta al realizar el procedimiento:
- **Error tipo I (α):** rechazar H0 cuando H0 es verdadera.
- **Error tipo II (β):** no rechazar H0 cuando H0 es falsa.
- **Potencia:** probabilidad de detectar un efecto definido cuando realmente existe; potencia = 1 − β.

La elección de α y la potencia deseada deben considerarse en el diseño del estudio y en el tamaño de muestra.

## 6.5. Etapas generales de una prueba estadística

1. Formular la pregunta de investigación y definir la variable respuesta y los grupos o parámetro de interés.
2. Formular H0 y HA, especificando si el test es bilateral o unilateral.
3. Elegir el test apropiado según el tipo de variable, número de grupos, independencia o apareamiento y condiciones de aplicación.
4. Verificar las condiciones de aplicación y calcular el estadístico del test.
5. Obtener e interpretar el valor P, compararlo con α y formular una conclusión estadística en el contexto de la pregunta.

La conclusión debe identificar qué se comparó, en qué dirección se observó el resultado, el test utilizado y el valor P. Cuando sea posible, se debe complementar con estimaciones e intervalos de confianza.

## 6.6. Condiciones generales de aplicación

Las presentaciones destacan tres principios generales:
- Los individuos deben seleccionarse de manera aleatoria cuando el diseño lo requiere para justificar la inferencia.
- En estudios experimentales, la intervención o tratamiento debe asignarse aleatoriamente cuando corresponda.
- Las observaciones deben ser independientes: una observación no debe poder deducirse, ni siquiera parcialmente, de otra.

Además, cada test tiene condiciones particulares, que deben verificarse. No basta con ejecutar el test en un programa para que sus resultados sean válidos.

---

# 7. Comparación de medias de dos grupos: test t de Student

## 7.1. ¿Cuándo se utiliza?

El test t de Student permite comparar medias de una variable cuantitativa entre dos grupos o dos series. Ejemplos:
- Animales enfermos frente a sanos.
- Animales muertos frente a sobrevivientes.
- Grupo control frente a grupo tratado.
- Medición antes y después en los mismos individuos.

La decisión fundamental es determinar si los grupos son independientes o si las observaciones están apareadas.

## 7.2. Dos muestras independientes

Se utiliza cuando los individuos de un grupo no son los mismos que los del otro y no existe correspondencia individual entre observaciones.

Hipótesis bilateral habitual:
H0: μ1 = μ2.
HA: μ1 ≠ μ2.

### Test t con varianzas iguales
La versión clásica con varianzas iguales supone:
- Observaciones independientes.
- Distribución aproximadamente normal dentro de cada grupo, especialmente con muestras pequeñas.
- Varianzas poblacionales iguales o suficientemente similares.

Los grados de libertad son n1 + n2 − 2. La estimación combinada de la varianza (pooled variance) es:
sp² = {[(n1 − 1)s1² + (n2 − 1)s2²] / (n1 + n2 − 2)}.

El error estándar de la diferencia de medias es:
SE(x̄1 − x̄2) = sp × √(1/n1 + 1/n2).

El estadístico t compara la diferencia observada entre medias con su error estándar:
t = (x̄1 − x̄2) / SE(x̄1 − x̄2), bajo H0 de diferencia nula.

### Test t para varianzas desiguales (Welch)
Cuando no es razonable asumir varianzas iguales, se utiliza el test t para varianzas desiguales. Su error estándar se basa en las varianzas y tamaños de muestra de cada grupo:
SE = √(s1²/n1 + s2²/n2).
Los grados de libertad se ajustan mediante una aproximación. No se debe imponer la versión de varianzas iguales cuando las condiciones no son defendibles.

### Verificación de condiciones
Examinar la distribución de los datos en cada grupo, la presencia de valores extremos, la independencia y la similitud de varianzas. Las pruebas de normalidad y de igualdad de varianzas pueden apoyar la evaluación, pero no sustituyen la inspección de los datos ni el razonamiento sobre el diseño.

El test t puede ser relativamente robusto frente a desviaciones moderadas de la normalidad en determinadas condiciones, especialmente con tamaños de muestra adecuados, pero esto no justifica ignorar desviaciones graves, valores extremos o tamaños muy desiguales.

## 7.3. Dos series apareadas

Se utiliza cuando cada observación de una serie corresponde a una observación de la otra:
- Los mismos individuos medidos antes y después.
- Pares de individuos emparejados según criterios definidos.
- Mediciones repetidas en las mismas unidades.

El análisis se realiza sobre las diferencias individuales:
di = valor 1 − valor 2.

Se calcula la media de las diferencias y se prueba si la diferencia media poblacional es cero:
H0: μd = 0.
El test t apareado equivale a un test t de una muestra aplicado a las diferencias. Su condición de normalidad se refiere principalmente a la distribución de las diferencias, no necesariamente a cada serie por separado.

No se debe tratar un diseño apareado como si fueran dos grupos independientes, porque se perdería la estructura de la correspondencia.

## 7.4. Interpretación y presentación

Informar las medias de cada grupo, la diferencia estimada, el intervalo de confianza, el valor P y el test utilizado. Una formulación adecuada incluye el nombre de la variable, los grupos, la dirección de la diferencia y el resultado estadístico.

No se debe concluir que dos grupos son iguales simplemente porque P > 0,05. La ausencia de significación estadística no demuestra equivalencia.

---

# 8. Comparación de proporciones: tablas de contingencia, χ² y McNemar

## 8.1. Variables cualitativas y proporciones

Para comparar proporciones se trabaja con variables categóricas. Primero se organizan los conteos en una **tabla de contingencia**, que muestra el número de observaciones para cada combinación de categorías de dos variables cualitativas.

Una tabla 2 × 2 tiene dos categorías para cada una de las variables. Las proporciones se calculan a partir de los conteos y del denominador apropiado.

## 8.2. Test χ² de Pearson

Se utiliza para evaluar la asociación entre dos variables categóricas cuando las observaciones son independientes y las frecuencias esperadas son adecuadas.

Hipótesis:
- H0: las variables son independientes; no existe asociación.
- HA: las variables no son independientes; existe asociación.

Bajo H0, se calculan las frecuencias esperadas. Para una celda:
Eij = (total de la fila i × total de la columna j) / total general.

El estadístico es:
χ² = Σ [(Oij − Eij)² / Eij],
donde O representa la frecuencia observada y E la frecuencia esperada.

Los grados de libertad para una tabla r × c son:
(r − 1)(c − 1).

Cuanto mayor sea la discrepancia entre frecuencias observadas y esperadas, mayor será el estadístico χ² y más evidencia puede haber contra la independencia.

### Condiciones y precauciones
- Observaciones independientes.
- Frecuencias esperadas suficientemente grandes para la aproximación χ².
- En una tabla 2 × 2, el material destaca la regla de frecuencias esperadas de al menos 5.
- Para tablas r × c, el criterio presentado es que al menos 80 % de las celdas tengan frecuencias esperadas ≥ 5.

Si las frecuencias esperadas son demasiado pequeñas, considerar el test exacto de Fisher para tablas 2 × 2, según el diseño y las condiciones.

## 8.3. Test exacto de Fisher

Se utiliza especialmente para comparar proporciones en tablas 2 × 2 cuando los tamaños son pequeños o las frecuencias esperadas no permiten confiar en la aproximación χ². Calcula una probabilidad exacta bajo la hipótesis nula, en lugar de depender de la aproximación asintótica del chi-cuadrado.

## 8.4. Test de McNemar para proporciones apareadas

Se utiliza para comparar proporciones en datos apareados, por ejemplo:
- Los mismos individuos clasificados antes y después de una intervención.
- Dos métodos diagnósticos aplicados a los mismos individuos.
- Observaciones emparejadas.

En una tabla 2 × 2 apareada, la información relevante está en las parejas discordantes (b y c), es decir, aquellas en las que el resultado cambia entre las dos mediciones. Las parejas concordantes no aportan información directa a la comparación del cambio.

El test de McNemar evalúa si los dos tipos de discordancia son compatibles con la misma frecuencia bajo H0. El curso señala como referencia que el total de discordantes b + c debe ser suficientemente grande (regla indicada: ≥ 10) para la aproximación correspondiente; con pocos discordantes se requiere un procedimiento exacto.

No se debe usar Pearson como si las observaciones fueran independientes cuando se trata de mediciones repetidas o pares.

## 8.5. Selección del método para proporciones

- Una proporción frente a un valor de referencia: intervalo de confianza o test para una proporción.
- Dos o más grupos independientes: χ² de Pearson; Fisher en una tabla 2 × 2 cuando las frecuencias esperadas son pequeñas.
- Dos proporciones apareadas: McNemar.
- Tablas con más de dos categorías: χ² de Pearson si se cumplen las condiciones; considerar la estructura de la tabla y las frecuencias esperadas.

---

# 9. Comparación de medias de más de dos grupos: ANOVA

## 9.1. ANOVA de un criterio (one-way ANOVA)

El análisis de varianza de un criterio permite comparar la media de una variable cuantitativa entre más de dos grupos definidos por una variable categórica.

Ejemplo: comparar la media de una medida clínica entre tres tratamientos.

Hipótesis:
- H0: μ1 = μ2 = μ3 = … = μk.
- HA: al menos dos medias poblacionales son diferentes.

ANOVA no identifica por sí solo cuáles grupos difieren; primero evalúa si existe evidencia de diferencias globales entre las medias.

## 9.2. Principio de ANOVA

ANOVA compara:
- Variabilidad **entre grupos**: cuánto se separan las medias de los grupos de la media general.
- Variabilidad **dentro de los grupos**: cuánto varían las observaciones alrededor de la media de su propio grupo.

Bajo H0, las medias poblacionales son iguales y la variabilidad entre grupos debería ser comparable con la variabilidad dentro de los grupos. Si la variabilidad entre grupos es mucho mayor que la variabilidad intragrupo, el estadístico F aumenta.

F = cuadrado medio entre grupos / cuadrado medio dentro de grupos.

El cuadrado medio se calcula dividiendo la suma de cuadrados por sus grados de libertad.

Para k grupos y N observaciones:
- Grados de libertad entre grupos: k − 1.
- Grados de libertad intragrupo: N − k.
- Grados de libertad total: N − 1.

La suma de cuadrados total se descompone en suma de cuadrados entre grupos y suma de cuadrados intragrupo.

## 9.3. Condiciones de aplicación

Las condiciones habituales que deben revisarse incluyen:
- Independencia de las observaciones.
- Distribución aproximadamente normal de los residuos dentro de los grupos, especialmente con tamaños pequeños.
- Homogeneidad o similitud de varianzas entre grupos.

La robustez de ANOVA depende del grado de incumplimiento, del equilibrio de los tamaños de grupo y de la magnitud de las desviaciones. No se deben ignorar violaciones importantes.

## 9.4. Interpretación del resultado global

Si P ≤ α, se rechaza H0 y se concluye que existe evidencia de que al menos dos medias difieren. No significa que todas las medias sean diferentes.

Si P > α, no se rechaza H0. No se demuestra que todas las medias sean idénticas.

Ejemplo de redacción del material: informar las medias de los grupos y señalar que se observó una diferencia estadísticamente significativa entre las medias (P y nombre del test).

## 9.5. Comparaciones múltiples

Después de un ANOVA global significativo, pueden realizarse comparaciones múltiples para identificar qué grupos difieren. La realización de muchas comparaciones aumenta el riesgo de falsos positivos si no se controla el error asociado a las comparaciones. Se debe utilizar un procedimiento de comparación múltiple apropiado y reportar qué comparación se realizó.

No se debe seleccionar arbitrariamente pares de grupos sin considerar el problema de multiplicidad.

## 9.6. ANOVA de medidas repetidas

Cuando se mide a los mismos individuos en varias ocasiones o bajo varias condiciones, las observaciones están relacionadas. Se utiliza un enfoque de medidas repetidas, como ANOVA de un criterio para medidas repetidas, cuando sus condiciones son apropiadas.

La estructura de dependencia debe respetarse; no se deben analizar las mediciones repetidas como si fueran observaciones independientes.

---

# 10. Correlación y regresión lineal simple

## 10.1. Preguntas de asociación

A veces el objetivo no es comparar grupos, sino estudiar la relación entre dos variables:
- ¿Y aumenta o disminuye cuando X aumenta?
- ¿Cuánto cambia Y cuando X aumenta una unidad?
- ¿Existe una relación lineal entre X y Y?

Un diagrama de dispersión es el primer recurso para examinar la forma, dirección, fuerza aproximada y posibles valores atípicos de la relación.

## 10.2. Correlación de Pearson

El coeficiente de correlación de Pearson, r (o ρ para el parámetro poblacional), mide la fuerza y dirección de la asociación lineal entre dos variables cuantitativas.

- r se encuentra entre −1 y +1.
- r > 0: asociación lineal positiva.
- r < 0: asociación lineal negativa.
- r cercano a 0: asociación lineal débil o ausencia de asociación lineal.
- |r| cercano a 1: asociación lineal fuerte.

El signo indica la dirección; el valor absoluto indica la fuerza de la asociación lineal. Un r cercano a cero no descarta una relación no lineal.

La correlación es simétrica: intercambiar X e Y no cambia r. No establece por sí sola cuál variable explica o causa a la otra.

## 10.3. Condiciones y cautelas de Pearson

Examinar:
- Que ambas variables sean cuantitativas.
- Que la relación sea aproximadamente lineal.
- Que no haya valores extremos influyentes que distorsionen la correlación.
- Que las observaciones sean independientes.
- Para la inferencia clásica sobre la correlación, considerar las condiciones de distribución conjunta requeridas por el procedimiento.

La significación estadística no equivale a importancia biológica o clínica. Con muestras grandes, una correlación pequeña puede ser estadísticamente significativa; con muestras pequeñas, una asociación relevante puede no alcanzar significación.

## 10.4. Test de correlación

La hipótesis nula habitual es H0: ρ = 0. El test evalúa si existe evidencia de una asociación lineal poblacional distinta de cero. La prueba clásica utiliza una distribución t con n − 2 grados de libertad.

El valor P no informa por sí solo de la fuerza de la relación: debe presentarse también r y, cuando sea apropiado, su intervalo de confianza.

## 10.5. Coeficiente de determinación R²

En el contexto de regresión lineal simple, R² = r². Representa la proporción de la variabilidad observada de Y explicada por el modelo lineal con X en la muestra.

R² no indica causalidad, no demuestra que el modelo sea correcto y no debe interpretarse como porcentaje de Y causado por X.

## 10.6. Regresión lineal simple

Modelo:
Y = β0 + β1X + ε
y su estimación:
ŷ = b0 + b1X.

- **β0 / b0 (intercepto):** valor esperado o predicho de Y cuando X = 0, si ese valor tiene sentido dentro del contexto.
- **β1 / b1 (pendiente):** cambio promedio esperado en Y por cada aumento de una unidad de X.
- **ε:** término de error o variación no explicada por el modelo.

La regresión es direccional: se define X como variable explicativa y Y como variable respuesta. A diferencia de la correlación, intercambiar X e Y cambia el modelo.

## 10.7. Interpretación de la pendiente

Si b1 = 2,5, se interpreta que por cada unidad adicional de X, el valor medio predicho de Y aumenta en 2,5 unidades, dentro del rango y contexto de los datos. La pendiente describe una asociación modelada; no prueba causalidad.

El intercepto solo tiene una interpretación sustantiva si X = 0 es un valor relevante y está dentro de un rango razonable de los datos.

## 10.8. Condiciones de regresión lineal

Examinar:
- Relación lineal entre X e Y.
- Independencia de los errores.
- Variabilidad aproximadamente constante de los residuos (homocedasticidad).
- Distribución aproximadamente normal de los residuos para la inferencia clásica.
- Ausencia de observaciones excesivamente influyentes.

Se deben examinar gráficos de dispersión y residuos. La normalidad requerida para inferencia se refiere a los errores/residuos del modelo, no necesariamente a que X e Y por separado tengan distribución normal.

## 10.9. Correlación no es causalidad

Una correlación puede deberse a una relación directa, a una variable de confusión, a una estructura común o al azar. Para sostener causalidad se requiere un diseño y argumentos adicionales. La interpretación debe distinguir asociación estadística, importancia biológica/clínica y causalidad.

---

# 11. Introducción a los análisis multifactoriales

## 11.1. Análisis unifactorial y multifactorial

Un análisis unifactorial considera una variable explicativa principal. Un análisis multifactorial incorpora varias variables explicativas para estudiar sus efectos simultáneamente y, en ciertos modelos, sus interacciones.

Ventajas:
- Permite estudiar varios factores en el mismo análisis.
- Puede controlar o ajustar por otras variables incluidas en el modelo.
- Permite examinar si el efecto de un factor cambia según otro factor.
- Puede reducir la variabilidad residual cuando se incorporan factores relevantes.

El ajuste solo controla las variables incluidas y correctamente especificadas en el modelo; no elimina automáticamente todo sesgo o confusión.

## 11.2. ANOVA de dos criterios (two-way ANOVA)

Se utiliza cuando una variable respuesta es cuantitativa y se estudian dos factores categóricos.

Ejemplo: efecto del tratamiento y de la paridad sobre una medida cuantitativa.

Permite estudiar:
1. **Efecto principal del factor A:** diferencias asociadas con A, considerando los niveles de B.
2. **Efecto principal del factor B:** diferencias asociadas con B, considerando los niveles de A.
3. **Interacción A × B:** si el efecto de A cambia según el nivel de B, o viceversa.

## 11.3. Interacción

Existe interacción cuando la diferencia asociada a un factor no es constante en todos los niveles del otro factor. Por ejemplo, un tratamiento puede producir una diferencia importante en un grupo de paridad y una diferencia pequeña o distinta en otro.

Cuando la interacción es importante, los efectos principales aislados pueden ser engañosos. La interpretación debe centrarse en los efectos simples o comparaciones dentro de los niveles pertinentes de los factores.

La ausencia de interacción significa que no se detecta evidencia de que el efecto de un factor dependa del otro, dentro de la precisión del estudio; no demuestra que todos los efectos sean idénticos.

## 11.4. Bloques completos aleatorizados

Un diseño en bloques completos permite controlar una fuente de variación conocida que no es el tratamiento de interés. Por ejemplo, la granja puede ser un bloque y los tratamientos se asignan dentro de cada granja.

El objetivo es separar la variabilidad atribuible al bloque de la variabilidad residual, aumentando la precisión de la comparación del tratamiento cuando el bloqueo está bien diseñado.

La asignación de tratamientos debe respetar la aleatorización prevista. Los bloques deben estar definidos por una característica pertinente antes de analizar los resultados.

## 11.5. Regresión lineal múltiple

Modelo general:
Y = β0 + β1X1 + β2X2 + … + βpXp + ε.

Permite estudiar la asociación entre una variable respuesta cuantitativa y varias variables explicativas simultáneamente.

- βj representa el cambio esperado en Y por unidad de aumento de Xj, manteniendo constantes las demás variables del modelo.
- Los coeficientes son efectos ajustados o asociaciones condicionadas a las otras variables incluidas.
- La interpretación depende de la codificación y escala de las variables.

Condiciones generales:
- Relación aproximadamente lineal entre respuesta y predictores en la forma especificada.
- Independencia de errores.
- Homocedasticidad.
- Normalidad aproximada de los residuos para inferencia clásica.
- Ausencia de colinealidad excesiva y de observaciones influyentes.
- Especificación adecuada del modelo.

## 11.6. Variables cualitativas en regresión

Las variables categóricas pueden incorporarse mediante variables indicadoras (dummy). Para una variable con k categorías se utiliza normalmente una categoría de referencia y k − 1 indicadores.

Cada coeficiente de categoría representa una diferencia ajustada respecto de la categoría de referencia, manteniendo constantes las demás covariables. La interpretación debe mencionar explícitamente cuál es la categoría de referencia.

## 11.7. Regresión logística: introducción

La regresión logística se utiliza cuando la variable respuesta es binaria, por ejemplo, supervivencia/no supervivencia o enfermo/no enfermo.

Modela la probabilidad de que ocurra un evento mediante el logit:
logit(p) = ln[p/(1 − p)] = β0 + β1X1 + … + βpXp.

Los coeficientes están expresados en escala de log-odds. Al exponenciarlos se obtienen odds ratios:
OR = exp(β).

- OR > 1: mayores odds del evento por unidad de aumento del predictor (o respecto de la categoría de referencia).
- OR < 1: menores odds.
- OR = 1: ausencia de asociación en la escala de odds.

Un odds ratio no es lo mismo que un riesgo relativo ni que una diferencia de probabilidades. La interpretación depende de la codificación del evento y de las variables.

---

# 12. Métodos no paramétricos

## 12.1. ¿Cuándo utilizarlos?

Los métodos no paramétricos no requieren asumir una distribución paramétrica específica para los datos de la misma manera que muchos métodos clásicos. Muchos se basan en rangos (ranks) en lugar de los valores originales.

Se consideran cuando las condiciones de aplicación de un método paramétrico no se cumplen de manera importante, por ejemplo, por distribución muy asimétrica o muestras pequeñas. Antes de elegirlos, también se puede evaluar si una transformación es razonable.

Si las condiciones del método paramétrico se cumplen, el curso indica que generalmente se prefiere el método paramétrico correspondiente. Los métodos no paramétricos no son automáticamente mejores ni están libres de supuestos.

## 12.2. Sign test (prueba de signos)

Puede utilizarse para evaluar una mediana frente a un valor de referencia o para analizar diferencias en datos apareados cuando no se desea asumir normalidad de las diferencias.

### Una muestra
Se compara cada observación con la mediana hipotética:
- Signo + si está por encima.
- Signo − si está por debajo.
- Los valores iguales a la mediana hipotética no aportan signo y se tratan según el procedimiento.

Bajo H0, las probabilidades de estar por encima o por debajo son iguales (π = 0,5), en las condiciones del test. El número de signos positivos puede analizarse con una distribución binomial; para muestras suficientemente grandes puede utilizarse una aproximación normal con corrección de continuidad.

### Datos apareados
Se calcula la diferencia de cada par y se registra si es positiva o negativa. Se evalúa si hay un predominio sistemático de diferencias positivas o negativas.

Es sencillo, pero utiliza solo la dirección del cambio y no su magnitud; por ello puede tener menos potencia que otros métodos que aprovechan los rangos de las diferencias.

## 12.3. Wilcoxon signed-rank test

Se utiliza para datos apareados cuando se desea analizar las diferencias teniendo en cuenta tanto su dirección como sus rangos.

Pasos conceptuales:
1. Calcular las diferencias dentro de cada par.
2. Excluir diferencias iguales a cero según el procedimiento.
3. Ordenar los valores absolutos de las diferencias.
4. Asignar rangos; los empates reciben rangos promedio.
5. Recuperar el signo original de cada diferencia.
6. Comparar las sumas de rangos positivos y negativos.

Es una alternativa no paramétrica al test t apareado. Su interpretación clásica se relaciona con la distribución de las diferencias y requiere condiciones, como simetría de las diferencias para interpretar un desplazamiento de localización de manera apropiada.

## 12.4. Wilcoxon rank-sum / Mann–Whitney U

Se utiliza para comparar dos grupos independientes cuando no se cumplen adecuadamente las condiciones del test t para dos muestras.

Pasos:
1. Reunir las observaciones de ambos grupos.
2. Ordenarlas conjuntamente.
3. Asignar rangos; los valores empatados reciben el rango promedio.
4. Calcular la suma de rangos de cada grupo.
5. Evaluar si la distribución de rangos difiere entre los grupos.

El curso presenta el uso de la suma de rangos del grupo más pequeño y el cálculo de la aproximación correspondiente cuando el tamaño total es suficientemente grande. Para tamaños pequeños se utilizan valores exactos o tablas.

No debe describirse automáticamente como una prueba de diferencia de medias. Evalúa diferencias en la distribución de los valores/rangos; bajo supuestos adicionales puede interpretarse como una diferencia de localización.

## 12.5. Kruskal–Wallis

Es una alternativa no paramétrica a ANOVA de un criterio para comparar más de dos grupos independientes. Se basa en rangos de todas las observaciones combinadas.

Una diferencia significativa indica que al menos una distribución de grupo difiere; no identifica por sí sola qué pares difieren. Se requieren comparaciones posteriores apropiadas si se desea localizar las diferencias, controlando la multiplicidad.

## 12.6. Friedman

Es una alternativa no paramétrica para comparar más de dos condiciones relacionadas o medidas repetidas. Se basa en rangos dentro de cada bloque o individuo, respetando el apareamiento.

## 12.7. Selección general de alternativas

| Situación | Método paramétrico | Alternativa no paramétrica |
|---|---|---|
| Una muestra frente a un valor de referencia | Test t de una muestra | Sign test (mediana) |
| Dos muestras independientes | Test t independiente | Wilcoxon rank-sum / Mann–Whitney |
| Dos series apareadas | Test t apareado | Wilcoxon signed-rank o sign test |
| Más de dos grupos independientes | ANOVA de un criterio | Kruskal–Wallis |
| Más de dos condiciones relacionadas | ANOVA de medidas repetidas | Friedman |

La elección depende del tipo de variable, el diseño, el tamaño muestral y las condiciones de aplicación. No se debe elegir una prueba únicamente porque produce un valor P.

---

# 13. Tipos de estudio y tamaño de muestra

## 13.1. Diseño de estudio

Un estudio bien diseñado debe:
- Responder adecuadamente a la pregunta de investigación.
- Reducir el riesgo de sesgos.
- Utilizar un número de animales científicamente justificado.
- Optimizar tiempo, dinero, personal y otros recursos.

El tipo de estudio depende de la pregunta: describir la frecuencia y distribución de un fenómeno, estudiar factores asociados o evaluar una intervención.

## 13.2. Estudios descriptivos y analíticos

### Estudios descriptivos
Buscan describir la frecuencia y distribución de una enfermedad o fenómeno. No tienen como objetivo principal investigar asociaciones causales.

Ejemplos:
- **Reporte de caso:** describe un caso clínico, a menudo raro o inusual.
- **Serie de casos:** describe características de un conjunto de casos.
- **Estudio transversal descriptivo:** describe una población en un momento o período definido.

### Estudios analíticos
Buscan evaluar asociaciones entre exposiciones o factores y resultados de salud.

Pueden ser:
- **Observacionales:** el investigador observa exposiciones y resultados sin asignar la exposición.
- **Experimentales:** el investigador asigna una intervención o tratamiento, idealmente de manera aleatoria cuando corresponde.

## 13.3. Estudio transversal

Mide exposición y resultado en una población en un momento o período definido.

Usos:
- Describir características de una población.
- Estimar prevalencia.
- Explorar asociaciones.

Ventajas:
- Puede ser relativamente rápido.
- Permite estudiar varias variables en un mismo momento.
- Es útil para estimar prevalencia.

Limitación central:
- Generalmente no permite establecer con claridad la secuencia temporal entre exposición y enfermedad.
- Permite estimar prevalencia, no incidencia.

**Prevalencia** es la proporción de individuos que presentan una condición en una población en un momento o período definido. **Incidencia** mide la aparición de nuevos casos en una población en riesgo durante un período.

## 13.4. Estudio de cohorte

Se identifica una población según exposición o característica y se realiza seguimiento para observar la aparición del resultado.

Puede ser prospectivo o retrospectivo, según cuándo se recolectan los datos respecto del desarrollo del estudio.

Usos:
- Estudiar la ocurrencia de nuevos casos.
- Estimar incidencia.
- Evaluar asociaciones entre exposición y resultado.

Ventajas:
- Permite establecer mejor la secuencia temporal.
- Puede estudiar varios resultados asociados con una exposición.
- Es útil para estimar incidencia.

Limitaciones:
- Puede requerir mucho tiempo y recursos.
- Puede perder participantes durante el seguimiento.
- Puede ser poco eficiente para resultados muy raros.

## 13.5. Estudio de casos y controles

Se seleccionan individuos según el resultado:
- Casos: presentan la enfermedad o resultado.
- Controles: no presentan el resultado.

Luego se compara la exposición previa entre los grupos.

Ventajas:
- Útil para enfermedades o resultados raros.
- Puede ser más rápido y menos costoso que seguir una cohorte.
- Permite estudiar varias exposiciones.

Limitaciones:
- Puede presentar sesgo de selección y sesgo de recuerdo/información.
- La selección depende del estado de enfermedad.
- No permite estimar directamente la incidencia a partir de la muestra seleccionada.
- La medida de asociación habitual es el odds ratio.

## 13.6. Estudios experimentales y ensayos controlados aleatorizados

En un estudio experimental el investigador asigna una intervención. En un ensayo controlado aleatorizado, los individuos se asignan aleatoriamente a grupos de tratamiento o control.

La aleatorización busca equilibrar, en promedio, factores conocidos y desconocidos entre los grupos. El diseño debe definir la unidad de asignación, los tratamientos, el grupo control, los resultados y el seguimiento.

La validez depende también de la ejecución, el cumplimiento, las pérdidas, la medición de resultados y el análisis.

## 13.7. Tamaño de muestra

El tamaño de muestra debe justificarse científicamente antes de realizar el estudio. Depende de la pregunta y del objetivo estadístico.

Para estimar un parámetro, considerar:
- Nivel de confianza.
- Precisión o margen de error deseado.
- Variabilidad esperada (o proporción esperada).
- Diseño de muestreo y posibles pérdidas.

Para comparar grupos, considerar:
- Diferencia mínima de interés que se desea detectar.
- Variabilidad esperada.
- Nivel de significación α.
- Potencia deseada (1 − β).
- Número y relación entre grupos.
- Diseño independiente, apareado o de medidas repetidas.
- Pérdidas esperadas y restricciones prácticas.

En general:
- Mayor precisión requiere mayor tamaño muestral.
- Mayor variabilidad requiere mayor tamaño.
- Detectar diferencias más pequeñas requiere mayor tamaño.
- Mayor potencia requiere mayor tamaño.
- Un α más estricto suele requerir mayor tamaño.

No existe un tamaño de muestra universal. Debe calcularse para el resultado primario, el diseño y el análisis previsto. No se debe justificar el tamaño únicamente por conveniencia o por el número de animales disponibles.

---

# 14. Marco integrador para seleccionar un método estadístico

La selección comienza con la pregunta de investigación, la variable respuesta y el diseño. La siguiente secuencia resume la lógica presentada en el curso.

## 14.1. Preguntas que deben resolverse

1. ¿Cuál es la variable respuesta?
2. ¿Es cuantitativa o cualitativa?
3. Si es cuantitativa, ¿cómo es su distribución?
4. ¿Se desea estimar un parámetro, comparar grupos o estudiar una asociación?
5. ¿Cuántos grupos o condiciones se comparan?
6. ¿Las observaciones son independientes o apareadas/repetidas?
7. ¿Se cumplen las condiciones del método paramétrico?
8. ¿Qué estimación, intervalo de confianza y prueba responden mejor a la pregunta?

## 14.2. Guía general de selección

| Pregunta / tipo de datos | Diseño | Método posible |
|---|---|---|
| Estimar una media | Una muestra cuantitativa | Media e IC; test t de una muestra frente a referencia |
| Estimar una proporción | Una muestra cualitativa binaria | Proporción e IC; test para una proporción |
| Comparar dos medias | Dos grupos independientes | Test t independiente; Welch si varianzas desiguales |
| Comparar dos medias | Dos series apareadas | Test t apareado |
| Comparar más de dos medias | Grupos independientes | ANOVA de un criterio |
| Comparar más de dos condiciones | Medidas repetidas | ANOVA de medidas repetidas |
| Comparar dos proporciones | Grupos independientes | χ² de Pearson; Fisher si corresponde |
| Comparar dos proporciones | Datos apareados | McNemar |
| Comparar asociación entre variables categóricas | Observaciones independientes | χ² de Pearson |
| Estudiar asociación lineal entre dos cuantitativas | Dos variables cuantitativas | Correlación de Pearson |
| Predecir una variable cuantitativa a partir de otra | Y cuantitativa, X explicativa | Regresión lineal simple |
| Ajustar una respuesta cuantitativa por varios factores | Y cuantitativa, varios predictores | Regresión lineal múltiple |
| Respuesta binaria | Y binaria, uno o más predictores | Regresión logística |
| Dos grupos independientes con condiciones paramétricas no adecuadas | Datos independientes | Wilcoxon rank-sum / Mann–Whitney |
| Dos series apareadas con condiciones paramétricas no adecuadas | Datos apareados | Wilcoxon signed-rank o sign test |
| Más de dos grupos independientes con condiciones paramétricas no adecuadas | Grupos independientes | Kruskal–Wallis |
| Más de dos condiciones relacionadas | Medidas repetidas | Friedman |

Esta tabla es una guía inicial, no un sustituto de revisar las condiciones y el diseño.

---

# 15. Interpretación y comunicación de resultados

## 15.1. Significación estadística e importancia práctica

Una diferencia estadísticamente significativa no necesariamente es grande o importante desde el punto de vista clínico, veterinario o biológico. Una diferencia pequeña puede resultar significativa con una muestra muy grande. Una diferencia relevante puede no resultar significativa con una muestra pequeña o imprecisa.

Siempre que sea posible, considerar conjuntamente:
- Magnitud de la diferencia o asociación.
- Intervalo de confianza.
- Valor P.
- Relevancia biológica o clínica.
- Calidad del diseño y posibles sesgos.

## 15.2. Conclusiones ajustadas a la evidencia

Evitar:
- “H0 es verdadera” cuando P > 0,05.
- “No existe efecto” solo porque no se obtuvo significación.
- “X causa Y” basándose únicamente en correlación o regresión observacional.
- “Todos los grupos son diferentes” después de un ANOVA significativo.
- “El test demuestra equivalencia” cuando no se diseñó un análisis de equivalencia.
- Interpretar un odds ratio como si fuera directamente un riesgo relativo.

Preferir:
- “No se encontró evidencia estadística suficiente para rechazar H0”.
- “Se observó evidencia de una diferencia/asociación estadísticamente significativa”.
- “La estimación sugiere…, con un IC que indica la precisión…”.
- “El resultado representa una asociación y no demuestra causalidad”.

## 15.3. Elementos mínimos de un reporte

Según el tipo de análisis, reportar:
- Población, muestra y grupos comparados.
- Variable respuesta y variables explicativas.
- Medidas descriptivas apropiadas.
- Método estadístico utilizado.
- Condiciones de aplicación relevantes.
- Estimación del efecto o diferencia.
- Intervalo de confianza, cuando corresponda.
- Valor P.
- Conclusión en el contexto de la pregunta.
- Limitaciones del diseño o del análisis relevantes para interpretar el resultado.

---

# 16. Conceptos que deben mantenerse diferenciados

1. **Población ≠ muestra.** La muestra es observada; la población es el conjunto al que se desea generalizar.
2. **Parámetro ≠ estadístico.** El parámetro describe la población; el estadístico se calcula en la muestra.
3. **Desviación estándar ≠ error estándar.** La primera describe dispersión de observaciones; el segundo, precisión del estimador.
4. **Distribución de datos ≠ distribución de muestreo.** Una describe observaciones individuales; la otra describe un estadístico entre muestras.
5. **Intervalo de confianza ≠ valor P.** El IC informa sobre estimación y precisión; el valor P evalúa compatibilidad con H0.
6. **No rechazar H0 ≠ demostrar H0.**
7. **Correlación ≠ regresión.** La correlación es simétrica; la regresión define una respuesta y uno o más predictores.
8. **Asociación ≠ causalidad.**
9. **ANOVA significativo ≠ todas las medias diferentes.** Significa que al menos dos difieren.
10. **Grupos independientes ≠ datos apareados.** El diseño determina el test.
11. **χ² de Pearson ≠ McNemar.** Pearson se utiliza para observaciones independientes; McNemar para proporciones apareadas.
12. **Método no paramétrico ≠ método sin supuestos.** Cada prueba tiene condiciones propias.
13. **Prevalencia ≠ incidencia.** La prevalencia describe casos existentes; la incidencia, casos nuevos durante un período.
14. **Odds ratio ≠ riesgo relativo.** Son medidas distintas y no deben intercambiarse automáticamente.

---

# 17. Alcance y fidelidad a las presentaciones

Este documento sintetiza los temas de los cursos 1 a 14 de PTM6601. Los ejemplos de las presentaciones incluyen contextos veterinarios y de producción animal, como perros, vacas, terneros, aves, tratamientos, enfermedades, supervivencia y parámetros sanguíneos.

La base de conocimiento debe interpretarse dentro del alcance del material del curso. Cuando una pregunta requiera una fórmula, condición, excepción, ejemplo numérico o detalle que no esté desarrollado aquí, se debe consultar la presentación original correspondiente. No se deben inventar criterios ni atribuir al profesor reglas que no estén respaldadas por las diapositivas.

**Presentaciones incluidas:**
1. Introduction aux statistiques.
2. Statistiques descriptives.
3. Organisation et visualisation des données.
4. Lois de distribution.
5. Statistiques inférentielles.
6. Test d’hypothèse statistique.
7. Tests pour comparer les moyennes de deux groupes.
8. Tests pour comparer des proportions.
9. Tests pour comparer les moyennes de plus de deux groupes.
10. Corrélation et régression linéaire simple.
11. Introduction aux analyses multifactorielles.
12. Méthodes non paramétriques.
13. Types d’étude et taille de l’échantillon.
14. Récapitulatif.
