# Manual del Tema UNRN para Marp

Este documento describe cómo usar el tema UNRN en presentaciones Marp.

## Configuración inicial

En el frontmatter de tu archivo Markdown:

```yaml
---
marp: true
theme: UNRN
paginate: true
header: ''
footer: ''
size: 4:3
---
```

---

## Resumen de clases

| Clase base   | Variante `-dark` | Variante `-accent` |
|--------------|------------------|-------------------|
| `lead`       | `lead-dark`      | `lead-accent`     |
| `centered`   | `centered-dark`  | `centered-accent` |
| `compact`    | `compact-dark`   | `compact-accent`  |
| `code`       | *(ya es dark)*   | `code-accent`     |
| `cols`       | `cols-dark`      | `cols-accent`     |
| `glyph`      | `glyph-dark`      | `glyph-accent`      |
| `glyph-text` | `glyph-text-dark` | `glyph-text-accent` |
| `inverse`    | —                 | —                   |

**Colores:**
- Base: fondo blanco `#fff`
- Dark: fondo oscuro `#1b2437`
- Accent: fondo rojo `#eb2141`

---

## Clases básicas

### `lead` - Portada y secciones

Ideal para la primera diapositiva o separadores de sección.

```markdown
<!-- _class: lead -->

# Título Principal
## Subtítulo
Autor / Fecha
```

#### Variantes de lead

```markdown
<!-- _class: lead-dark -->
# Título en fondo oscuro

<!-- _class: lead-accent -->
# Título en fondo rojo
```

### `inverse` - Fondo rojo

Invierte colores: fondo rojo (#eb2141), texto blanco.

```markdown
<!-- _class: inverse -->

# <!-- fit --> ¿Preguntas?
```

### `centered` - Contenido centrado

Centra todo el contenido vertical y horizontalmente.

```markdown
<!-- _class: centered -->
# Título centrado

<!-- _class: centered-dark -->
# Centrado en fondo oscuro

<!-- _class: centered-accent -->
# Centrado en fondo rojo
```

### `code` - Para código

Fondo oscuro optimizado para bloques de código.

```markdown
<!-- _class: code -->

# Ejemplo de función

\`\`\`python
def saludar(nombre):
    return f"Hola, {nombre}!"
\`\`\`
```

#### Variante code-accent

```markdown
<!-- _class: code-accent -->

# Código en fondo rojo

\`\`\`python
print("Destacado!")
\`\`\`
```

### `compact` - Más contenido

Reduce el tamaño de fuente para incluir más información.

```markdown
<!-- _class: compact -->
# Muchos puntos
- Punto 1
- Punto 2

<!-- _class: compact-dark -->
# Compact oscuro

<!-- _class: compact-accent -->
# Compact rojo
```

---

## Layouts de dos columnas

Permiten dividir la diapositiva en dos columnas iguales. El título ocupa el ancho completo, luego el segundo y tercer elemento van a cada columna.

### `cols` - Columnas fondo blanco

```markdown
<!-- _class: cols -->

# Comparación

![Imagen izquierda](imagen1.png)

![Imagen derecha](imagen2.png)
```

### `cols-dark` - Columnas fondo oscuro

```markdown
<!-- _class: cols-dark -->

# Código vs Resultado

\`\`\`python
print("Hola")
\`\`\`

Salida:
Hola
```

### `cols-accent` - Columnas fondo rojo

```markdown
<!-- _class: cols-accent -->

# Antes y Después

❌ Incorrecto

✅ Correcto
```

### Combinaciones posibles en columnas

| Columna izquierda | Columna derecha |
|-------------------|-----------------|
| Imagen            | Imagen          |
| Imagen            | Texto           |
| Imagen            | Código          |
| Código            | Código          |
| Código            | Texto           |
| Texto             | Texto           |

---

## Diapositivas Glyph (caracter grande)

Para crear diapositivas de impacto con un símbolo o caracter que ocupa casi toda la pantalla.

### `glyph` - Fondo blanco

```markdown
<!-- _class: glyph -->

# ¿?
## ¿Preguntas?
```

### `glyph-dark` - Fondo oscuro

```markdown
<!-- _class: glyph-dark -->

# {}
## Estructuras de datos
```

### `glyph-accent` - Fondo rojo

```markdown
<!-- _class: glyph-accent -->

# ¡!
## ¡Importante!
```

### Símbolos sugeridos

| Símbolo | Uso sugerido                    |
|---------|---------------------------------|
| `¿?`    | Preguntas, dudas                |
| `¡!`    | Importante, alerta              |
| `{}`    | Código, estructuras             |
| `</>`   | HTML, web                       |
| `#`     | Temas, hashtags                 |
| `@`     | Menciones, contacto             |
| `&`     | Conexiones, uniones             |
| `∞`     | Infinito, continuidad           |
| `→`     | Siguiente, transición           |
| `✓`     | Completado, correcto            |
| `✗`     | Incorrecto, error               |

---

## Glyph con texto a la derecha

Para diapositivas con un símbolo grande a la izquierda y texto explicativo a la derecha.

### `glyph-text` - Fondo blanco

```markdown
<!-- _class: glyph-text -->

# ¿?
## ¿Dudas?

Pueden preguntar ahora o después de clase.
```

### `glyph-text-dark` - Fondo oscuro

```markdown
<!-- _class: glyph-text-dark -->

# {}
## Estructuras

- Listas
- Diccionarios
- Tuplas
```

### `glyph-text-accent` - Fondo rojo

```markdown
<!-- _class: glyph-text-accent -->

# ¡!
## Importante

No olviden entregar antes del viernes.
```

---

## Fondos SVG personalizados

Las variantes `-dark` y `-accent` tienen un placeholder para agregar fondos SVG. En el archivo `UNRN.css`, busca:

```css
/* background-image: url("data:image/svg+xml,..."); */
```

Y reemplaza con tu SVG codificado en data URI. Ejemplo:

```css
background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='40' fill='%23ffffff20'/%3E%3C/svg%3E");
```

---

## Directivas útiles de Marp

### Ocultar paginación en una diapositiva

```markdown
<!-- _paginate: false -->
```

### Ocultar header/footer en una diapositiva

```markdown
<!-- _header: '' -->
<!-- _footer: '' -->
```

### Ajustar título al ancho

```markdown
# <!-- fit --> Texto que se ajusta
```

### Imagen centrada

```markdown
![center](imagen.png)
```

---

## Colores del tema

| Variable            | Color     | Uso                    |
|---------------------|-----------|------------------------|
| `--color-background`| `#fff`    | Fondo principal        |
| `--color-foreground`| `#1b2437` | Texto, fondo dark      |
| `--color-highlight` | `#eb2141` | Acentos, fondo accent  |

---

## Ejemplo completo

```markdown
---
marp: true
theme: UNRN
paginate: true
---

<!-- _class: lead -->

# Mi Presentación
## Tema interesante
Universidad Nacional de Río Negro

---

# Contenido normal

- Punto uno
- Punto dos
- Punto tres

---

<!-- _class: lead-dark -->

# Sección Oscura
## Nueva parte

---

<!-- _class: cols -->

# Comparación

![](antes.png)

![](despues.png)

---

<!-- _class: compact-dark -->

# Mucho contenido en oscuro

- Item 1
- Item 2
- Item 3
- Item 4

---

<!-- _class: glyph -->

# ¿?
## ¿Preguntas?

---

<!-- _class: inverse -->

# <!-- fit --> ¡Gracias!
```
