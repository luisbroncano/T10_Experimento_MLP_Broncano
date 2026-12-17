# T10 — Experimento controlado en PyTorch

**Estudiante:** Luis Angel Broncano Marcelo  
**Curso:** Unidad 4 — Test 3 (archivos de trabajo identificados como Test 10)  
**Universidad:** Universidad de Santiago de Chile

## Objetivo
Comparar dos perceptrones multicapa (MLP) bajo un diseño controlado y contrastarlos con un baseline analítico Euler–Bernoulli. La única diferencia entre MLP A y MLP B es el número de neuronas de la capa oculta.

## Protocolo reproducible
- Semilla fija: 2026.
- Dataset: 100 observaciones, 20 vigas y cinco casos por viga.
- División agrupada por `beam_id`: 12 vigas para train, 4 para validation y 4 para test.
- Escalamiento ajustado solo con train.
- MLP A: 32 neuronas; MLP B: 64 neuronas; una capa oculta ReLU en ambas.
- Optimizador Adam, tasa 0.003, `weight_decay=0.0001`, hasta 1000 épocas.
- Selección mediante RMSE de validation; test se evalúa una sola vez al final.
- Baseline calculado de manera independiente de la columna objetivo.

## Resultados de test (mm)

| Método | MAE | RMSE |
|---|---:|---:|
| MLP A (32 neuronas) | 1.9071 | 3.3512 |
| MLP B (64 neuronas) | 1.8670 | 3.2644 |
| Euler–Bernoulli | 0.0367 | 0.0541 |

MLP B se seleccionó por validation. El baseline obtuvo menor error en test; no se exige superar la referencia física. El CSV declara origen `sintetico_analitico_con_cortante`, por lo que los datos no deben describirse como ensayos físicos ni como resultados ANSYS. El conjunto pequeño y las geometrías reservadas limitan la generalización.

## Archivos
La siguiente revisión incorpora los archivos fuente reproducibles: notebook, CSV, métricas, fuente LaTeX, bibliografía y dependencias. La figura se genera al ejecutar el notebook. El PDF y el ZIP de entrega Moodle se mantienen como artefactos de entrega separados.

## Ejecución
Instalar las dependencias de `requirements.txt`, dejar el notebook y el CSV en la misma carpeta y ejecutar todas las celdas en orden en Jupyter, VS Code o Colab. La ejecución genera `curvas.png` y `metricas.json`.

Para compilar el informe, usar una distribución LaTeX con Biber y ejecutar:
```bash
pdflatex informe.tex
biber informe
pdflatex informe.tex
pdflatex informe.tex
```

## Declaración de uso de IA
Se utilizó asistencia generativa para apoyar la estructuración del código y la redacción. Los resultados numéricos se obtienen de la ejecución del notebook y se registran en `metricas.json`.
