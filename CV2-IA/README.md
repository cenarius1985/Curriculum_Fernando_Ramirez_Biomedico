# CV-FJRS — Curriculum Vitae de Fernando Ramírez Sarmiento

CV en LaTeX con formato moderno de **Ingeniero/a de Datos**: una página, cabecera con banda de color, chips de competencias y barras de skills. Autocontenido (no requiere clases externas, solo paquetes estándar).

## Estructura del proyecto

```
CV-FJRS/
├── main.tex                  # Plantilla + orquestador (paleta, \cvsection, \cventry, \chip, \skillbar)
├── coordinador.py            # Script de compilación (pdflatex/tectonic, detecta MiKTeX)
├── src/secciones/            # Contenido por sección
│   ├── 00-cabecera.tex       # Banda de color: nombre, contacto, foto circular
│   ├── 01-perfil.tex         # Perfil + chips de competencias
│   ├── 02-experiencia.tex    # Experiencia profesional
│   ├── 03-educacion.tex      # Educación y certificaciones
│   └── 04-columna-derecha.tex # Skills, bases de datos, herramientas, idiomas, intereses, referencia
├── img/                      # Fotografía (Fernando.png)
└── build/                    # Salida: main.pdf (no versionar)
```

## Cómo compilar

```bash
python coordinador.py
```

El PDF queda en `build/main.pdf`. Usa `pdflatex` (detecta MiKTeX automáticamente) o `tectonic` como alternativa.

## Cómo editar

- **Contenido:** modifica el archivo correspondiente en `src/secciones/`.
- **Colores:** cambia los `HTML` de la paleta en `main.tex` (`accent`, `accentdark`, etc.).
- **Skills (barras):** en `04-columna-derecha.tex`, `\skillbar{Nombre}{largo verde}{largo total}` con largos absolutos en mm (evita desbordes).
- **Chips:** `\chip{Texto}` en cualquier sección.
- **Foto:** reemplaza `img/Fernando.png`.
