# Aprendizaje escolar y acceso a supermercados: dos miradas para el Gobierno Regional Metropolitano

**Big Idea:** el rezago de Chile en PISA no se explica solo por ingreso ni por gasto en educación, y la oferta de supermercados de la Región Metropolitana está concentrada en pocos grupos empresariales. Para el GORE RM, la prioridad es la efectividad del gasto educativo y mirar quién es dueño de los locales, no solo cuántos hay.

## Preguntas
- **P1 (Banco Mundial):** ¿cómo se ubica el aprendizaje PISA de Chile frente a economías de su grupo de ingreso y a la OCDE, y cuánto de esa brecha se explica por el ingreso y el gasto público en educación?
- **P2 (OpenStreetMap):** ¿qué tan concentrada está la oferta de supermercados de la Región Metropolitana entre grupos empresariales y cómo se distribuye en el territorio?

## Hallazgos
1. **TITULO_B1**
   ![Distribución del puntaje PISA por grupo de ingreso, con Chile destacado](figures/b1_distribucion.png)
2. **TITULO_B2**
   ![Relación entre PIB per cápita y puntaje PISA, con Chile destacado](figures/b2_relacion.png)
3. **TITULO_B5**
   ![Densidad de supermercados en el Gran Santiago y participación por grupo empresarial](figures/b5_geoespacial.png)

## Cómo reproducir
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sergio-tarque/dpl1056-pisa-supermercados/blob/main/notebooks/e1_analisis.ipynb)

1. Abrir el notebook con la insignia.
2. *Entorno de ejecución → Reiniciar y ejecutar todo.* Los datos se descargan desde las APIs; si no responden, se usan los respaldos de `data/`.
3. Dependencias: ver `requirements.txt` (las versiones se imprimen en la primera celda del notebook).

## Estructura
| Carpeta / archivo | Contenido |
|---|---|
| `notebooks/` | Notebook del análisis (`e1_analisis.ipynb`), sin salidas |
| `figures/` | Figuras de la E1 exportadas por código |
| `data/` |
