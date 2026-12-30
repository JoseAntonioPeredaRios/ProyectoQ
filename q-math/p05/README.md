# P05 · Laboratorio de funciones matemáticas

El [primer experimento de Q-Math](01-traslaciones.ipynb) estudia cómo una traslación modifica la gráfica, el vértice y las raíces de una cuadrática. Después aplica la misma regla a una afín y una exponencial y compara sus tasas de cambio promedio.

El [segundo experimento](02-secantes-y-derivada.ipynb) reduce el intervalo por ambos lados de un punto para relacionar la pendiente de la secante con la derivada. Incluye predicciones, una tabla, una figura y una deducción algebraica para que la completes.

## Cómo abrirlo

Ejecuta estos comandos desde la raíz del repositorio, en PowerShell con Python 3.14 instalado.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\q-math\p05\requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab .\q-math\p05\02-secantes-y-derivada.ipynb
```

Si ya existe el entorno con las dependencias, ejecuta solo el último comando. En VS Code puedes abrir el notebook y seleccionar `.venv` como kernel de Python.

## Criterio de aprendizaje

Escribe tus predicciones en cada notebook antes de ejecutar las celdas en orden.

- **Traslaciones.** Deduce el desplazamiento a partir de la fórmula, justifica cuántas raíces tiene una variante y calcula una tasa de cambio promedio a mano.
- **Secantes y derivada.** Calcula pendientes por ambos lados del punto, justifica su límite con álgebra y explica qué representa en la gráfica.

## Validación técnica

Ambos notebooks se ejecutaron de principio a fin con Python 3.14.7. Para traslaciones se comprobaron las tablas, las dos figuras y casos con dos, una y ninguna raíz real. Para secantes se comprobaron la tabla, los dos paneles de la figura y las pendientes con `x0 = 1` y `x0 = -1`.
