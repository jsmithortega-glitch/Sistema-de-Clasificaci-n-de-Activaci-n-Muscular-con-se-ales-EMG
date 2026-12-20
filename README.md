# Sistema de clasificación de activación muscular con señales EMG

Sistema en MATLAB que clasifica la activación muscular del antebrazo y la mano a partir de señales electromiográficas (EMG) de 8 canales, cuando **no se conoce con exactitud la ubicación de los electrodos**.

Cada clase del dataset corresponde a una acción muscular, y cada canal a un electrodo. El sistema estudia qué canal se activa más en cada acción y establece la relación entre ambos en las dos direcciones: de la acción al canal más activo y del canal al músculo implicado.

## Datos

- **Archivo requerido:** `EMG-data1.csv`. **No está incluido en este repositorio.**
- **Columnas:** `time`, `channel1` … `channel8` y `class`.
- **Clases:** 0 sin marcar, 1 reposo, 2 puño, 3 flexión, 4 extensión, 5 radial, 6 cubital y 7 palma.

**Fuente:** [EMG Signal for gesture recognition](https://www.kaggle.com/datasets/sojanprajapati/emg-signal-for-gesture-recognition), en Kaggle.

## Método

1. **Ventaneo:** la señal de cada canal se divide en ventanas de 200 muestras.
2. **Extracción de características** por ventana y canal: valor absoluto medio (MAV), longitud de onda (WL) y valor cuadrático medio (RMS). MAV y WL se calculan con la [EMG Feature Extraction Toolbox](https://la.mathworks.com/matlabcentral/fileexchange/71514-emg-feature-extraction-toolbox).
3. **Sistema experto:** para las clases 2 a 7, busca el canal con mayor activación y lo asocia con el músculo probable (por ejemplo, flexores de los dedos en el puño).
4. **Dos redes neuronales** (una capa oculta, entrenamiento con `trainscg`):
   - **Red 1:** clasifica la acción (clase) a partir de las características normalizadas, con 20 neuronas ocultas y partición 70 % entrenamiento / 30 % prueba. Se reporta la precisión y la matriz de confusión.
   - **Red 2:** asocia cada canal con un músculo usando MAV, WL y RMS de todas las clases, con 10 neuronas ocultas.

## Archivos

| Archivo | Contenido |
|---|---|
| `parte1.m` | Visualización de señales, activación por canal y clase, extracción de MAV, WL y RMS, y sistema experto. |
| `parte2.m` | Las dos redes neuronales. |
| `union.m` | Las dos partes anteriores en un solo script. |

## Cómo ejecutarlo

1. Descarga la [EMG Feature Extraction Toolbox](https://la.mathworks.com/matlabcentral/fileexchange/71514-emg-feature-extraction-toolbox) y deja su carpeta, llamada `EMG-Feature-Extraction-Toolbox`, junto a los scripts.
2. Coloca `EMG-data1.csv` en la misma carpeta.
3. Abre MATLAB en esa carpeta y ejecuta `union.m` (o `parte1.m` y luego `parte2.m`).

Requiere **MATLAB** con **Deep Learning Toolbox** (para `patternnet`) y **Statistics and Machine Learning Toolbox** (para `cvpartition`).

## Autoría

**Autores:** Jhullian Ortega y Tatiana Alejandra Ibarra Samboni. Universidad del Cauca, junio de 2025.
