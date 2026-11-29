# Modulacion-AM
Implementación y análisis de un sistema de modulación en amplitud utilizando Python.
# Crear el archivo README.md del proyecto

contenido_readme = """
# Implementación y análisis de un sistema de modulación en amplitud (AM)

## 1. Descripción del proyecto

Este proyecto implementa y analiza un sistema de modulación en amplitud (AM)
utilizando Python. Se estudia el comportamiento de una señal modulada bajo
diferentes condiciones de comunicación, incluyendo ruido, distorsión y
atenuación.

## 2. Objetivos

- Generar una señal de información de baja frecuencia.
- Generar una señal portadora de alta frecuencia.
- Implementar la modulación en amplitud.
- Analizar las señales en el dominio del tiempo y la frecuencia.
- Evaluar los efectos del ruido, la distorsión y la atenuación.
- Comparar los resultados mediante gráficas y métricas.

## 3. Herramientas utilizadas

- Python 3.13
- Jupyter Notebook 7.6.5
- NumPy
- Pandas
- Matplotlib
- SciPy

## 4. Parámetros de simulación

| Parámetro | Valor |
|---|---:|
| Frecuencia de muestreo | 10,000 Hz |
| Duración | 1 segundo |
| Frecuencia del mensaje | 5 Hz |
| Frecuencia portadora | 500 Hz |
| Amplitud del mensaje | 1 |
| Amplitud portadora | 1 |
| Índice de modulación | 0.8 |

## 5. Implementación de la modulación AM

Se utilizó la siguiente expresión matemática:

s(t) = Ac [1 + μ m(t)] cos(2π fc t)

Donde:

- Ac: amplitud de la portadora.
- μ: índice de modulación.
- m(t): señal de información.
- fc: frecuencia de la portadora.

## 6. Análisis realizados

### Señales originales
Se generó una señal sinusoidal de 5 Hz y una portadora de 500 Hz.

### Modulación AM
Se combinó la señal de información con la portadora para producir
una señal cuya amplitud cambia de acuerdo con el mensaje.

### Análisis de frecuencia
Se aplicó la Transformada Rápida de Fourier (FFT) para identificar
la portadora y las bandas laterales.

Se esperan componentes principales en:

- 495 Hz: banda lateral inferior.
- 500 Hz: frecuencia portadora.
- 505 Hz: banda lateral superior.

### Ruido
Se incorporó ruido blanco gaussiano para observar sus efectos
sobre la señal transmitida. También se calculó la relación señal-ruido (SNR).

### Distorsión
Se simuló distorsión por recorte de amplitud (clipping), limitando
los valores máximos de la señal.

### Atenuación
Se compararon escenarios con amplitud original, atenuación del 50%
y atenuación del 80%.

## 7. Resultados y observaciones

La modulación AM permitió observar cómo la envolvente de la portadora
representa la información transmitida.

El análisis de frecuencia permitió identificar la frecuencia portadora
y las bandas laterales.

El ruido introdujo variaciones aleatorias en la señal. La distorsión
modificó su forma de onda y la atenuación redujo su amplitud.

## 8. Estructura del proyecto

- Modulacion_AM.ipynb: notebook con el código y los análisis.
- resultados/: carpeta con las gráficas generadas.
- README.md: documentación del proyecto.

## 9. Conclusiones

La simulación permitió comprender el funcionamiento de la modulación
en amplitud y su aplicación en los sistemas de comunicación.

Se observó que el ruido, la distorsión y la atenuación afectan
el comportamiento de la señal transmitida. Por ello, es importante
analizar las condiciones del canal para evaluar la calidad
de una transmisión.

## 10. Ejecución

1. Instalar Python.
2. Instalar las librerías necesarias:
   pip install numpy pandas matplotlib scipy notebook
3. Abrir Jupyter Notebook:
   python -m notebook
4. Ejecutar las celdas del archivo Modulacion_AM.ipynb.
"""

with open("README.md", "w", encoding="utf-8") as archivo:
    archivo.write(contenido_readme)

print("README.md creado correctamente")
