# Guía de Estilo y Uso: Presentaciones UNRN (Marp)

Esta guía define las reglas, estructuras y estilos para la generación de diapositivas utilizando **Marp** con el tema institucional **UNRN**. Está optimizada para ser interpretada por Modelos de Lenguaje (LLMs) para asegurar consistencia y evitar desbordamiento de contenido.

---

## 1. Instrucciones Prioritarias para LLMs

Al generar contenido para estas presentaciones, el LLM debe seguir estas directivas estrictas:

1.  **Simplicidad y Concisión**: Las diapositivas NO son documentos de texto. Resume conceptos en viñetas cortas (máximo 6 palabras por línea).
2.  **Una Idea por Diapositiva**: Si un tema requiere más explicación, divídelo en múltiples diapositivas secuenciales en lugar de saturar una sola.
3.  **Control de Desbordamiento (Overflow)**:
    *   **Texto**: Máximo 7 líneas de contenido (excluyendo títulos) por diapositiva estándar.
    *   **Código**: Máximo 10-12 líneas de código por bloque. Si es más largo, dividir en partes lógicas.
    *   **Fit**: Usa `<!-- fit -->` en títulos (`#`) solo cuando sea estrictamente necesario para impacto visual, no para ajustar texto largo.
4.  **Estructura Visual**: Usa las clases predefinidas (`lead`, `inverse`, `code`, `centered`) según la semántica del contenido.

---

## 2. Configuración Global (Frontmatter)

Cada archivo `.md` debe comenzar con este bloque YAML exacto. No modificar `size` ni `theme`.

```yaml
---
marp: true
theme: UNRN
paginate: false
header: 'UNRN Andina'
footer: 'Curso de Ingreso - Ingeniería en Computación - UNRN Andina'
size: 4:3
---
```

---

## 3. Tipología de Diapositivas

Utiliza los comentarios directivos de Marp para aplicar estilos.

### A. Portada / Título Principal (`lead`)
Uso: Inicio de la presentación o cambio mayor de sección.
Características: Títulos gigantes, colores institucionales, texto alineado a la izquierda (títulos) y derecha (párrafos).

```markdown
<!-- _class: lead -->
<!-- _footer: 'Pie de página personalizado para la portada' -->

# <!-- fit --> Título Impactante
## Subtítulo descriptivo
Nombre del Presentador
```

### B. Diapositiva Estándar (Contenido)
Uso: Listas, explicaciones breves, imágenes + texto.
Características: Fondo blanco, texto oscuro, alineación centrada verticalmente.

```markdown
---
<!-- _header: 'Tema actual' -->

# Título de la diapositiva

* Punto clave uno
* Punto clave dos
    * Sub-punto (evitar más de 2 niveles de anidación)
* Punto clave tres
```

### C. Énfasis / Transición (`inverse`)
Uso: Datos importantes, recordatorios, separadores de sección.
Características: Fondo rojo (#eb2141), texto blanco.

```markdown
---
<!-- _class: inverse -->

# <!-- fit --> Concepto Clave
## Subtítulo explicativo
```

### D. Código Fuente (`code`)
Uso: Mostrar fragmentos de código.
Características: Fondo oscuro, resaltado de sintaxis, contenedor de código con borde.

```markdown
---
<!-- _class: code -->

# Ejemplo de Python

```python
def saludar(nombre):
    return f"Hola, {nombre}!"

print(saludar("Mundo"))
```
```

### E. Centrado Absoluto (`centered`)
Uso: Una sola frase impactante, una imagen sola, o una cita.

```markdown
---
<!-- _class: centered -->

# Solo este texto
(Centrado vertical y horizontalmente)
```

---

## 4. Manejo de Elementos Específicos

### Imágenes
*   **Fondo a la derecha**: `![bg right 70%](ruta/imagen.png)`
*   **Centrada**: `![center](ruta/imagen.png)`
*   **Ajuste**: Evita imágenes que compitan con el texto. Si hay mucha imagen, reduce el texto al mínimo.

### Notas del Orador
Uso: Explicaciones detalladas y que no entran en la diapositiva.

Sintaxis:
```markdown
<!--
Aquí van las notas para el orador.
El LLM debe poner aquí el detalle técnico profundo.
-->
```

---

## 5. Prevención de Overflow (Reglas de Contenido)

Para evitar que el contenido se salga de la diapositiva:

1.  **Límite de Caracteres en Títulos**: Máximo 40 caracteres si no usa `fit`.
2.  **Listas**:
    *   Máximo 5 items principales.
    *   Si hay sub-items, reducir items principales a 3.
3.  **Tablas**: Máximo 4 columnas y 5 filas. Si es mayor, usar una imagen o simplificar.
4.  **Código**: Si el código es ancho (>60 caracteres), usar saltos de línea.

---

## 6. CSS Mejorado (Referencia)

Para soportar estas reglas y mejorar la robustez contra el overflow, se recomienda actualizar el archivo `UNRN.css` con lo siguiente.

**Cambios clave respecto al original:**
*   Ajuste de `font-size` base para mejor lectura.
*   `pre` (bloque de código) con tamaño de fuente relativo (`1em`) en lugar de fijo (`30px`) para adaptarse mejor.
*   Clase `.compact` para diapositivas con más información de lo normal.
*   Ajuste de `blockquote` para que no rompa el layout.

