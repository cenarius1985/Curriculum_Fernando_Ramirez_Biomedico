# CV4 — Curriculum Vitae de Fernando Ramírez Sarmiento (Encargado de Proyectos)

Variante del CV enfocada al cargo de **Encargado de Proyectos del Hospital Claudio Vicuña**. Usa la misma plantilla que `CV2-IA` y `CV3-Jefe-Operaciones`: una página, cabecera con banda oscura, chips y barras de competencias. Autocontenida (solo paquetes estándar de LaTeX).

El contenido prioriza el ciclo de las iniciativas de inversión en salud: formulación, evaluación y presentación ante GORE, Servicio de Salud Valparaíso-San Antonio y MINSAL según la fuente de financiamiento, con los códigos **I-22** (estudios de diseño), **I-29** (infraestructura hospitalaria) e **I-33** (equipamiento médico). En `02-experiencia.tex` cada viñeta lleva un comentario (`% P1` … `% P6`) que indica a qué función del cargo aporta.

## Estructura del proyecto

```
CV4-Encargado-Proyectos/
├── main.tex                          # Plantilla + orquestador (paleta, \cvsection, \cventry, \chip, \skillbar)
├── coordinador.py                    # Script de compilación (pdflatex, detecta MiKTeX; tectonic como alternativa)
├── Curriculum_Encargado_Proyectos.pdf # PDF final para postular (copia de build/main.pdf)
├── src/secciones/                    # Contenido por sección
│   ├── 00-cabecera.tex               # Banda de color: nombre, título, contacto, foto, chips de áreas
│   ├── 01-perfil.tex                 # Perfil profesional
│   ├── 02-experiencia.tex            # Experiencia (viñetas mapeadas a funciones del cargo)
│   ├── 03-educacion.tex              # Educación y formación complementaria
│   └── 04-columna-derecha.tex        # Competencias, analítica, herramientas, normativa, referencias
├── img/                              # Fotografía (Fernando.png)
└── build/                            # Salida: main.pdf (no versionar)
```

## Cómo compilar

```bash
python coordinador.py
```

El PDF queda en `build/main.pdf`. Después de compilar, copiarlo a `Curriculum_Encargado_Proyectos.pdf` si se quiere actualizar el PDF de postulación.

## Cómo editar

- **Contenido:** modifica el archivo correspondiente en `src/secciones/`.
- **Colores:** cambia los `HTML` de la paleta en `main.tex` (`accent`, `accentdark`, etc.).
- **Skills (barras):** en `04-columna-derecha.tex`, `\skillbar{Nombre}{largo azul}{largo total}` con largos absolutos en mm. Mantener los nombres en 20 caracteres o menos para que la barra no se salga de la columna.
- **Chips:** `\chip{Texto}` en cualquier sección; `\darkchip{Texto}` para los de la cabecera.
- **Foto:** reemplaza `img/Fernando.png`.
- **Referencias:** en `04-columna-derecha.tex`.
- La página está al límite (28,8 cm de 29,0 útiles): todo texto nuevo requiere un recorte equivalente en otro lado.
