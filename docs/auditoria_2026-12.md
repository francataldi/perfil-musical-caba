# Auditoría del proyecto (diciembre 2026)

Rama: `auditoria-2026-12`. Este archivo no cambia código ni datos: son hallazgos, preguntas y esqueletos para que vos decidas y escribas.

Todos los números salen de `data/interim/eventos_geolocalizados.parquet` y del repo tal como está en `main` (commit `98d0ddd`).

---

## 1. Dónde estás

```mermaid
flowchart LR
    E0[Etapa 0<br/>protocolo] --> E1[Etapa 1<br/>descarga] --> E2[Etapa 2<br/>barrio y bloques] --> E3[Etapa 3<br/>etiquetar géneros] --> E4[Etapa 4<br/>panel composicional] --> E5[Etapa 5<br/>exploración] --> E6[...]
    style E0 fill:#9be7a5
    style E1 fill:#9be7a5
    style E2 fill:#9be7a5
    style E3 fill:#ffe08a
```

- **Cerradas:** etapas 0, 1 y 2. El proyecto está en pausa desde el 27 de noviembre.
- **Próxima:** etapa 3 (etiquetado de géneros).
- **Tests:** 60 pasan y 5 se saltean porque `composition-stats` no está instalado (65 en total, coincide con el README).

### Qué falta para el gate de la etapa 3

| Pieza | Estado |
|---|---|
| Taxonomía de los 8 géneros escrita en un YAML con reglas | no existe |
| Criterio de "qué cuenta como música en vivo" | no existe (ver hallazgo 4) |
| Cascada de etiquetado (texto → artista → venue → OTRO) | no existe |
| Muestra de 200 eventos etiquetados a mano | no existe |
| Accuracy ≥ 0,75, ningún género con recall < 0,5, OTRO < 25 % | no medido |

### Documentos desactualizados

- Las instrucciones del proyecto en claude.ai dicen "Etapa actual: 0".
- `ROADMAP.md` (última actualización 7 de agosto) dice "49 tests", pide verificar a mano el top 30 de venues y más abajo dice que ya está verificado, y todavía lista `playwright install chromium` como pendiente de la etapa 1.
- `docs/01_fuentes.md` dice que BA Data tiene unos 200 eventos y que Alternativa Teatral es la fuente principal; hoy BA Data es la única fuente y tiene 5315 filas.
- `docs/00_protocolo.md` habla de 48 barrios y de "2017–2019 más 2022"; los datos son 2018, 2019 y 2022, y solo 43 barrios tienen algún evento.
- El `CLAUDE.md` del proyecto dice "no saltar la validación manual de la Etapa 4", pero el etiquetado es la etapa 3.

**Pregunta:** si un reclutador abre el repo hoy, ¿qué documento lee primero y qué etapa cree que estás haciendo?

---

## 2. Hallazgos, del más grave al más chico

### Hallazgo 1: el panel trimestral está casi vacío

El protocolo fija un panel barrio × trimestre. Con los 4544 eventos del panel (sin 2020 y 2021):

| Grano | Celdas | Con 0 eventos | Con ≥ 10 | Con ≥ 30 | Barrios con todas sus celdas ≥ 10 |
|---|---|---|---|---|---|
| Trimestre | 516 (43 × 12) | 193 (37 %) | 124 | 30 | 2 |
| Semestre | 258 | 71 | 100 | 43 | 7 |
| Año | 129 | 21 | 69 | 42 | 18 |

La mediana de eventos por celda trimestral es **2**.

Pensá en una celda con 2 eventos, uno de rock y uno de tango. Su composición es

$$
x = (0{,}5;\ 0{,}5;\ 0;\ 0;\ 0;\ 0;\ 0;\ 0)
$$

y el reemplazo de ceros tiene que inventar 6 de las 8 partes. El CLR de esa celda depende casi entero del prior del reemplazo, no de lo que pasó en el barrio.

Preguntas:

1. ¿Qué composición tiene una celda con 0 eventos? ¿Se descarta, se imputa o es un dato faltante?
2. Si 3 de cada 4 celdas tienen menos de 10 eventos, ¿el modelo está aprendiendo del barrio o del prior?
3. El plan de degradación del protocolo solo se dispara con menos de 3000 eventos o menos de 36 meses. ¿Cubre este caso?
4. Este conteo no mira los géneros, así que decidirlo ahora no contamina la validación. ¿Conviene enmendar el protocolo **antes** de etiquetar?

Esqueleto para que lo escribas vos:

```python
def diagnosticar_escasez_por_grano(eventos: pd.DataFrame, grano: str) -> pd.DataFrame:
    """Cuenta eventos por barrio y período para un grano dado.

    Args:
        eventos: un evento por fila, con columnas `barrio` y `fecha`.
        grano: "trimestre", "semestre" o "anio".

    Returns:
        Una fila por grano con: celdas totales, celdas en 0, celdas >= 10,
        celdas >= 30 y barrios con todas sus celdas >= 10.
    """
    # TODO: armar la columna de período según el grano
    # TODO: completar con ceros los pares barrio-período que no aparecen
    # TODO: resumir
    ...
```

### Hallazgo 2: un bloque de CV tiene el 73 % de los eventos

Los bloques espaciales están balanceados por cantidad de barrios, no por cantidad de eventos:

| Bloque | Barrios con eventos | Eventos | % |
|---|---|---|---|
| 0 | 15 | 672 | 15 % |
| 1 | 15 | 3313 | 73 % |
| 2 | 5 | 497 | 11 % |
| 3 | 8 | 62 | 1 % |

El bloque 1 tiene a La Boca (1245 eventos, más de un cuarto del panel).

Preguntas:

1. Cuando el bloque 1 queda afuera, ¿con qué porcentaje de los datos entrena el modelo?
2. Un bloque de test con 62 eventos repartidos en 8 barrios y 12 trimestres, ¿mide algo?
3. ¿El error promedio de la CV debería pesar igual a los 4 bloques?

### Hallazgo 3: la columna `artistas` está vacía

`artistas` vale `[]` en los 4544 eventos, porque `01_descarga_ba_data.py` la deja así. La cascada de la especificación empieza por Spotify con el nombre del artista: hoy no tiene entrada.

En cambio, cerca del 43 % de los títulos o descripciones nombran el género (tango, folklore, jazz, orquesta, coro, sinfónica, etc.).

Además, Spotify cambió su API en febrero de 2026 para las apps en modo desarrollo (búsqueda limitada, cuenta Premium, se sacaron campos). Hay reportes de que el endpoint de artista ya no devuelve géneros, aunque la guía oficial no lo confirma.

- Guía de migración de Spotify: https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide
- Nota de TechCrunch: https://techcrunch.com/2026/02/06/spotify-changes-developer-mode-api-to-require-premium-accounts-limits-test-users/
- Reporte en el foro de Spotify: https://community.spotify.com/t5/Spotify-for-Developers/Get-Artist-API-is-not-returning-any-or-all-Genres/td-p/6880841

Preguntas:

1. ¿Qué paso de la cascada puede funcionar hoy con los datos que tenés?
2. Antes de construir la cascada entera, ¿no conviene probar Spotify con 20 artistas locales y ver qué devuelve?
3. Si el texto ya nombra el género en casi la mitad de los casos, ¿por qué no es el primer paso?

```python
def extraer_artistas_del_titulo(titulo: str, descripcion: str) -> list[str]:
    """Saca nombres de artistas de un título tipo "Fulano en concierto".

    Args:
        titulo: título del evento tal como viene de BA Data.
        descripcion: descripción del evento, puede estar vacía.

    Returns:
        Lista de nombres, posiblemente vacía.
    """
    # TODO: decidir qué patrones cubrir ("X en vivo", "X presenta", "X + Y")
    # TODO: decidir qué hacer con ciclos ("CICLO ...", 160 títulos)
    ...


def etiquetar_por_texto(titulo: str, descripcion: str, reglas: dict) -> str | None:
    """Devuelve un género si el texto lo nombra sin ambigüedad, si no None."""
    # TODO: las reglas salen del YAML de la taxonomía
    ...
```

### Hallazgo 4: no todo lo que dice MUSICA es un recital

Con una búsqueda gruesa de palabras (TALLER, CLASE, CHARLA, SEMINARIO, MUESTRA, INSCRIPCION, etc.) aparecen unos 784 eventos, cerca del 17 %. Ejemplos reales:

- "INSCRIPCION A LOS TALLERES DEL PROGRAMA ORQUESTA JUVENIL DEL SUR"
- "TALLER DE RAP Y LITERATURA"
- "TALLER DE ORQUESTA"

La cifra es una cota gruesa: la regex también agarra cosas que sí son recitales.

Preguntas:

1. ¿Una inscripción a un taller dice algo sobre qué música suena en el barrio?
2. ¿Dónde queda escrito el criterio, para que la muestra de 200 se etiquete con la misma regla?

```python
def es_musica_en_vivo(titulo: str, descripcion: str) -> bool:
    """Decide si un evento es una presentación de música en vivo."""
    # TODO: escribir primero el criterio en docs/, después la regla
    ...
```

### Hallazgo 5: el gate del top 30 de venues no está cerrado del todo

De los 30 venues con más eventos: 9 están verificados a mano, 21 con geocoder y 5 siguen pendientes (285 eventos, 7 %). Tu propio gate decía "verificados a mano".

**Pregunta:** ¿el geocoder te alcanza como verificación, o lo cambiás en el protocolo para que el gate diga lo que realmente hiciste?

### Hallazgo 6: venues duplicados sin fusionar

Siguen separados en los datos:

| Variante A | Eventos | Variante B | Eventos |
|---|---|---|---|
| CENTRO CULTURAL GENERAL SAN MARTIN | 65 | CENTRO CULTURAL SAN MARTIN | 43 |
| ADAN BUENOS AIRES | 29 | ADAN BUENOSAYRES | 18 |
| TEATRO MONTE VIEJO | 6 | MONTEVIEJO | 2 |
| JULIAN CENTEYA (4 variantes) | 40, 33, 14, 6 | | |

El ROADMAP ya dice que hay que fusionarlos antes de la etapa 4.

**Pregunta:** si el paso "venue → género" de la cascada usa el historial del venue, ¿qué pasa con un venue partido en dos?

```python
def fusionar_venues_duplicados(eventos: pd.DataFrame, alias: dict[str, str]) -> pd.DataFrame:
    """Reemplaza cada nombre de venue por su nombre canónico."""
    # TODO: ¿el mapa de alias vive en un CSV versionado o en el código?
    ...
```

### Hallazgo 7: `closure` deja pasar NaN

```python
closure([1, np.nan, 2])  # devuelve [nan, nan, nan] sin error
```

El chequeo es `np.any(raw_parts <= 0)`, y `nan <= 0` da `False`. En agosto había un test para esto que ya no está.

**Pregunta:** ¿qué test escribirías para que no vuelva a pasar?

### Hallazgo 8: posible fuga en el baseline B1

B1 es la composición de la comuna. Si se calcula con todos los barrios de la comuna, incluye al barrio que se está prediciendo y a su bloque de test.

**Pregunta:** ¿con qué filas se calcula B1 en cada fold?

### Hallazgo 9: el hold-out y B2

El hold-out son los dos últimos trimestres (2022Q3 y 2022Q4). B2 usa el trimestre anterior, pero 2022Q1 viene después de un hueco de dos años.

**Pregunta:** ¿qué vale B2 en 2022Q1?

### Hallazgo 10: ceros estructurales

Hay 5 barrios sin ningún evento en todo el panel.

**Pregunta:** ¿un barrio sin eventos tiene "0 % de cada género" o no tiene composición? ¿Entra al modelo?

### Hallazgo 11: el código perdió las docstrings

El commit del 27 de noviembre (`d125ea7`) borró unas 1980 líneas, incluidas todas las docstrings. En agosto habías pedido nombres declarativos, pocos comentarios y docstrings que expliquen cada función y sus entradas. Hoy `composicional.py` no tiene ninguna.

Además:

- Nombres mezclados: `composicional.py` en inglés, `esquema.py` y `normalizacion.py` en castellano.
- `01_descarga_ba_data.py` redefine su propia `normalizar_texto_para_comparar` (no colapsa espacios) en vez de importar la de `src`.
- Los scripts usan `sys.path.insert` porque `pyproject.toml` no tiene sección `[project]`, así que no se puede hacer `pip install -e .`.

**Pregunta:** ¿qué regla del proyecto sigue vigente, "sin comentarios" o "docstrings que expliquen cada función"? Son compatibles, pero hoy el código cumple solo la primera.

### Hallazgo 12: los datos terminan en 2022

Es el mismo problema que el recomendador de películas: alguien que mire el proyecto en 2027 ve datos de hace 5 años. No pude entrar a data.buenosaires.gob.ar desde acá para ver si hay datos de 2023 en adelante.

**Pregunta:** ¿el dataset `actividades-culturales` tiene años nuevos? Si los tiene, ¿los sumás como hold-out real en vez de 2022Q3–Q4?

---

## 3. Propuesta de orden

```mermaid
flowchart TD
    A[Actualizar ROADMAP, fuentes e instrucciones] --> B[Decidir el grano del panel<br/>hallazgos 1 y 10]
    B --> C[Rehacer o pesar los bloques de CV<br/>hallazgo 2]
    C --> D[Escribir el criterio de música en vivo<br/>hallazgo 4]
    D --> E[Fusionar venues y cerrar el top 30<br/>hallazgos 5 y 6]
    E --> F[Probar Spotify con 20 artistas<br/>hallazgo 3]
    F --> G[Taxonomía YAML y cascada]
    G --> H[Muestra de 200 a mano y gate]
```

Todo lo que está antes de G se puede decidir sin mirar géneros, así que va como enmienda fechada al protocolo y no contamina la validación.

## 4. Lo que no toqué

- No cambié código, datos, tests ni el protocolo.
- No entrené nada.
- No toqué `main` ni abrí PR.
