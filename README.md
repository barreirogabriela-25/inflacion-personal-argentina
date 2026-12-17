# Calculadora de inflación personal (Argentina)

Script en Python que estima tu inflación mensual según en qué gastás tu plata, y la compara con el IPC del INDEC.

## Cómo usarlo

Necesitás Python 3. No requiere librerías externas.

```bash
python inflacion_personal.py
```

Elegís tu región y cargás tus gastos del mes anterior por rubro. Podés cargar varias personas y compararlas.

## Método

Promedio ponderado por gasto:

`inflación personal = Σ(gasto del rubro × variación del rubro) / gasto total`

Es una aproximación: usa la variación promedio de cada rubro, no los precios exactos de lo que comprás.

## Datos

INDEC, Índice de precios al consumidor, noviembre de 2026. Para actualizarlo, cambiá `MES`, `OFICIAL` y `DATOS` en el código.
