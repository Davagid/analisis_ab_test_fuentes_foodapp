# Análisis A/B Test de Fuentes — FoodApp

## Descripción
Análisis de datos realizado sobre la aplicación **FoodApp** con el objetivo de evaluar el impacto del cambio de fuentes tipográficas en la experiencia de los usuarios.  
El estudio incluye la limpieza de datos, análisis exploratorio (EDA), construcción del embudo de conversión y la evaluación estadística mediante pruebas **A/A/B** para verificar la validez del experimento.

## Objetivos
- Analizar el comportamiento de los usuarios a través del embudo de conversión.  
- Comprobar si el cambio de fuentes afecta las métricas clave de conversión.  
- Validar la correcta aleatorización mediante un test A/A y evaluar los resultados con pruebas de hipótesis.  
- Proporcionar conclusiones basadas en evidencia estadística sobre la eficacia del cambio de fuentes.

## Tecnologías y librerías
- **Python** (pandas, numpy, matplotlib, seaborn, scipy).  
- **Jupyter Notebook** (análisis reproducible y visualización).

## Conclusiones
- No se encontraron diferencias estadísticamente significativas entre los grupos A/A/B (p-value > 0.05 en todos los eventos).  
- Las tasas de conversión fueron prácticamente idénticas entre los tres grupos experimentales.  
- El cambio de fuentes **no afectó negativamente** la experiencia de los usuarios, pero **tampoco mostró mejoras significativas**.  
- Se recomienda mantener las fuentes actuales y considerar cambios de diseño más sustanciales si se busca un impacto visible en las métricas de conversión.  

## Instrucciones de uso
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/tu_usuario/analisis_ab_test_fuentes_foodapp.git
   cd analisis_ab_test_fuentes_foodapp
2. Instalar las dependencias:

    pip install -r requirements.txt

3. Abrir el notebook principal:

    notebooks/analisis_ab_test_fuentes_foodapp.ipynb

4. Ejecutar las celdas para reproducir el análisis y los resultados.

> Nota: las versiones y dependencias exactas sen encuentran en: `requirements.txt`.