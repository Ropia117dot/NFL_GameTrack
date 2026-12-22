# Radar de Talento NFL

Herramienta exploratoria para ayudar a un entrenador a decidir qué jugadores evaluar, a partir de su perfil físico en el NFL Combine y de su efectividad en el campo.

> No predice estrellas ni garantiza rendimiento. Es un punto de partida; la decisión requiere video, contexto y criterio del entrenador.

## Problemática

Los jugadores con pocas jugadas o bajo capital de draft pueden pasar desapercibidos, y de los nuevos casi solo se conoce el Combine. Buscamos identificar a quiénes vale la pena observar, tomando como referencia a jugadores destacados.

## Solución

| Módulo | Para quién | Qué entrega |
|---|---|---|
| Perfil físico | Jugadores nuevos | Parecido físico con jugadores Pro Bowl o All-Pro |
| Efectividad | Jugadores con jugadas en la NFL | Candidatos con alta tasa de jugadas exitosas |

Una jugada es exitosa si el EPA es positivo en ofensiva o negativo en defensa.

## Hipótesis y resultados

**H1. Agrupando por perfil físico se puede predecir quién es Pro.** No respaldada. Los grupos están poco definidos y la concentración de Pro es compatible con el azar (p entre 0.19 y 0.47, PCA 2D).

**H2. Se pueden encontrar jugadores con efectividad similar a un Pro.** Señal positiva, no concluyente. Candidatos de bajo capital de draft elegidos con 2023-2024 y probados en 2025:

| Prueba | Ventaja en tasa de éxito | p |
|---|---|---|
| Con todos | 4.3 puntos | 0.002 |
| Sin Pro | 3.5 puntos | 0.011 |
| Sin Pro y ajustando por equipo | 1.9 puntos | 0.088 |

Esta prueba usa una versión ajustada del modelo original del notebook.

**Combine.** No mejoró la predicción de llegar a 100 snaps frente a usar solo el draft, y no hubo evidencia suficiente de que jugadores físicamente parecidos rindan parecido.

## Datos

No se incluyen en el repositorio. Se necesitan estos CSV (drafts 2023 a 2025, 510 jugadores):

`players.csv`, `combine_results.csv`, `combine_tracking.csv`, `game_tracking_2023.csv`, `game_tracking_2024.csv`, `game_tracking_2025.csv`, `player_play.csv`, `games.csv`, `player_career_successes.csv`

## Archivos

| Archivo | Contenido |
|---|---|
| `gubber1_1_.ipynb` | Exploración, clustering, referencia Pro y KNN |
| `modelo_mejorado.py` | Tasa corregida, validación cruzada y prueba temporal |
| `pruebas_adicionales.py` | Pruebas sin Pro, ajuste por equipo y similitud física |

## Cómo ejecutar

El notebook está preparado para Google Colab y lee los CSV desde Google Drive.

1. Instala las dependencias si trabajas fuera de Colab: `pip install numpy pandas scipy scikit-learn matplotlib`
2. Ajusta la ruta de los datos y ejecuta el notebook. Los datos quedan en el diccionario `dfs`.
3. Copia `modelo_mejorado.py` en una celda nueva y ejecútala.
4. Haz lo mismo con `pruebas_adicionales.py`.

## Limitaciones

- Solo hay de 2 a 4 jugadores Pro por posición.
- La temporada de prueba es una sola (2025), con 13 candidatos activos.
- No se controlan down, distancia ni marcador.
- Se hicieron varias pruebas, así que un resultado cercano a 0.05 puede ser casualidad.

## Pendientes

- [ ] Usar `short_shuttle` y `three_cone` en el notebook (el código pide `shuttle` y `cone`).
- [ ] Corregir `combine_position` vacío en 248 filas de la validación.
- [ ] Excluir a los premiados de su propia distancia en la correlación de OL.
- [ ] Repetir la prueba temporal con 2026 completo, sin cambiar criterios.
