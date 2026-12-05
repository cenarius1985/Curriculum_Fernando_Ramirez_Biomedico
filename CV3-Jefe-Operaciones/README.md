# CV3 — Curriculum Vitae de Fernando Ramírez Sarmiento (Jefe de Operaciones)

Variante del CV enfocada a **gestión de operaciones en servicios de salud** (jefaturas de operaciones en clínicas y hospitales). Usa la misma plantilla que `CV2-IA`: una página, cabecera con banda oscura, chips y barras de competencias. Autocontenida (solo paquetes estándar de LaTeX).

El perfil y la experiencia se ordenaron según las funciones de un aviso de Jefe de Operaciones: supervisión del funcionamiento diario, coordinación entre áreas, continuidad operacional, mejora de procesos, optimización de recursos y seguimiento de estándares. En `02-experiencia.tex` cada viñeta lleva un comentario (`% F1` … `% F6`) que indica a qué función aporta.

## Estructura del proyecto

```
CV3-Jefe-Operaciones/
├── main.tex                       # Plantilla + orquestador (paleta, \cvsection, \cventry, \chip, \skillbar)
├── coordinador.py                 # Script de compilación (pdflatex, detecta MiKTeX; tectonic como alternativa)
├── Curriculum_Jefe_Operaciones.pdf # PDF final para postular (copia de build/main.pdf)
├── src/secciones/                 # Contenido por sección
│   ├── 00-cabecera.tex            # Banda de color: nombre, título, contacto, foto, chips de áreas
│   ├── 01-perfil.tex              # Perfil profesional
│   ├── 02-experiencia.tex         # Experiencia profesional (viñetas mapeadas a las funciones del aviso)
│   ├── 03-educacion.tex           # Educación y formación complementaria
│   └── 04-columna-derecha.tex     # Competencias, analítica, herramientas, normativa, idiomas, referencias
├── img/                           # Fotografía (Fernando.png)
└── build/                         # Salida: main.pdf (no versionar)
```

## Cómo compilar

```bash
python coordinador.py
```

El PDF queda en `build/main.pdf`. Después de compilar, copiarlo a `Curriculum_Jefe_Operaciones.pdf` si se quiere actualizar el PDF de postulación.

## Cómo editar

- **Contenido:** modifica el archivo correspondiente en `src/secciones/`.
- **Colores:** cambia los `HTML` de la paleta en `main.tex` (`accent`, `accentdark`, etc.).
- **Skills (barras):** en `04-columna-derecha.tex`, `\skillbar{Nombre}{largo azul}{largo total}` con largos absolutos en mm (evita desbordes). Mantener los nombres en 17 caracteres o menos para que la barra no se salga de la columna.
- **Chips:** `\chip{Texto}` en cualquier sección; `\darkchip{Texto}` para los de la cabecera.
- **Foto:** reemplaza `img/Fernando.png`.
- **Referencias:** en `04-columna-derecha.tex`.
