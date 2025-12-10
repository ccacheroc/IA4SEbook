# Guía para contribuir a IA4SEbook

¡Gracias por tu interés en contribuir a **IA4SEbook**!  
Este proyecto es un libro docente abierto sobre Inteligencia Artificial aplicada a la Ingeniería del Software. Todas las contribuciones son bienvenidas, desde la corrección de una errata hasta la incorporación de nuevos ejercicios o secciones completas.

---

## 1. Tipos de contribuciones bienvenidas

Puedes contribuir de muchas formas, por ejemplo:

- **Correcciones menores**
  - Erratas ortográficas o tipográficas.
  - Mejoras en la puntuación o redacción.
  - Correcciones de notación (símbolos, índices, etc.).

- **Mejoras de contenido**
  - Aclarar explicaciones confusas.
  - Añadir ejemplos más claros o basados en casos reales.
  - Proponer nuevos ejercicios y/o soluciones.

- **Correcciones conceptuales**
  - Señalar posibles errores conceptuales.
  - Proponer reformulaciones de definiciones, teoremas, o explicaciones.

- **Figuras y material visual**
  - Mejorar o redibujar figuras existentes.
  - Añadir nuevos diagramas, ilustraciones o esquemas.

- **Nuevo contenido**
  - Nuevas secciones en capítulos existentes.
  - Nuevos capítulos.
  - Apéndices con material complementario.

  - 
- **Infraestructura**
  - Mejoras en el proceso de compilación LaTeX.
  - Mejoras en el sitio web (Just the Docs).
  - Scripts auxiliares o configuración de CI.

Si no estás seguro de si algo encaja, puedes abrir primero un **Issue** para discutirlo.

---

## 2. Flujo básico de contribución

### 2.1. Pequeñas correcciones (vía interfaz web)

Si quieres corregir una errata muy concreta:

1. Ve al fichero correspondiente en GitHub (por ejemplo, `latex/src/cap2-xxx.tex`).
2. Haz clic en el icono de lápiz (*Edit this file*).
3. Edita el contenido.
4. En la parte inferior, elige **“Create a new branch for this commit and start a pull request”**.
5. Escribe un mensaje breve y envía el **Pull Request (PR)**.

Esto es ideal para cambios muy pequeños.

---

### 2.2. Contribuciones estándar (fork + rama + PR)

Para cambios algo más grandes, usa el flujo típico:

1. **Haz un fork** del repositorio en GitHub.
2. Clona tu fork en local:

   ```bash
   git clone https://github.com/ccacheroc/IA4SEbook.git
   cd IA4SEbook
   ```

3. Crea una rama descriptiva (ver sección de nombres de rama más abajo):

  ```bash
  git checkout -b fix/typo-cap2-notacion
  ```

4. Realiza tus cambios:

- Edita los `.tex` en `latex/src/`.
- Añade o modifica figuras en `latex/figures/`.
- Si es necesario, actualiza la web (ficheros `.md` en la raíz o en el árbol Just the Docs).

5. Comprueba que el libro compila (ver sección de compilación):

```bash
cd latex/src
latexmk -pdf main.tex
```

Si todo funciona, haz commit y sube la rama a tu fork:

```bash
git add .
git commit -m "Corrijo notación en el capítulo 2"
git push origin fix/typo-cap2-notacion
```

7. Desde GitHub, abre un Pull Request hacia la rama `main` del repositorio original.

El equipo del proyecto revisará tu PR, podrá hacer comentarios y, si todo está bien, lo fusionará.

---

## 3. Nombres de ramas

Para mantener el repositorio ordenado, por favor usa los siguientes criterios al crear una rama:

- Usa solo minúsculas, números, guiones (`-`) y barras (`/`).
- No uses espacios, acentos ni caracteres especiales.
- Sigue la estructura:

`tipo/descripcion-corta`

Tipos recomendados:

- `fix/...`  
  Correcciones pequeñas (typos, notación, ortografía).

- `feat/...`  
  Nuevo contenido (secciones, ejemplos, ejercicios).

- `docs/...`  
  Cambios en documentación del repositorio (`README`, `CONTRIBUTING`, etc.) o en las páginas web.

- `refactor/...`  
  Reorganización interna sin cambios de contenido (mover secciones, renombrar ficheros).

Ejemplos:

- `fix/typo-cap2-notacion`
- `feat/ejercicios-extra-cap3`
- `docs/actualizar-readme`
- `refactor/reorganizar-apendices`

---
## 4. Checklist antes de enviar un PR

- [ ] La rama sigue la convención de nombres indicada.
- [ ] Descripción clara del cambio y del motivo en el PR.
- [ ] El libro desde `latex/src/` está compilado, se ha renombrado como IA4SE.pdf y se ha copiado a `assets/` (si aplica).
- [ ] No se incluyen cambios no relacionados en el mismo PR.
- [ ] Si aplica, actualizar figuras en `latex/figures/` y la bibliografía en `latex/bib/`.
- [ ] En caso de cambios en scripts o configuración, incluir cómo probar localmente.


---
## 5. Estructura del repositorio

La estructura puede evolucionar, pero en líneas generales:

```text
IA4SEbook/
├── latex/
│   ├── src/          # Fuentes LaTeX del libro (main.tex, capítulos, etc.)
│   ├── figures/      # Figuras
│   └── bib/          # Bibliografía (.bib)
├── assets/
│   └── IA4SEbook.pdf # PDF compilado del libro
├── index.md          # Página principal del sitio (Just the Docs)
├── otros .md         # Otras páginas de la web
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE           # Licencia para el código y scripts
└── LICENSE-content   # Licencia para el contenido del libro
```

- Contenido principal del libro → en `latex/src/`.
- PDF publicado → en `assets/IA4SEbook.pdf`.
- Sitio web (Just the Docs) → ficheros `.md` en la raíz (y/o subdirectorios según se configure).

---

## 6. Guía de estilo para el contenido LaTeX

Para facilitar la revisión y mantener coherencia:

### Estructura de capítulos y secciones

- Respeta la estructura existente de capítulos (`cap1-...`, `cap2-...`, etc.).
- Usa `\section`, `\subsection`, `\subsubsection` de forma coherente.
- No cambies la numeración de capítulos sin necesidad.

### Etiquetas y referencias

- Todas las figuras, secciones y ecuaciones importantes deben tener `\label{...}`.
- Usa `\ref{...}` o `\autoref{...}` (según lo que se use en el proyecto) para referirte a ellas.
- Evita referencias “a pelo” tipo “ver más arriba” sin `\label`.

### Figuras

- Coloca las imágenes en `latex/figures/`.
- Usa nombres descriptivos y en minúsculas, por ejemplo: `fig-prompt-ejemplo.pdf`.
- Incluye siempre un `\caption{...}` informativo y una `\label{fig:...}`.

### Bibliografía y citas

- Añade las nuevas referencias en el/los archivo(s) `.bib` en `latex/bib/`.
- Usa el formato de citación establecido (por ejemplo, `\cite{AutorAno}`).
- Evita duplicar entradas bibliográficas.

### Idioma y estilo

- Mantén el mismo idioma que el resto de la sección/capítulo (habitualmente español).
- Evita cambios bruscos de tono (ni excesivamente coloquial ni excesivamente críptico).
- Mantén coherencia terminológica (mismos términos para los mismos conceptos).

### Nuevos comandos y paquetes

- Antes de definir nuevos comandos (`\newcommand`) o paquetes, comprueba si ya existe algo equivalente en el preámbulo.
- Si propones añadir un paquete nuevo, justifica por qué es necesario (por ejemplo, en el texto del PR).

---

## 7. Contribuir al sitio web (Just the Docs)

El sitio se genera con el tema Just the Docs, que usa Markdown. Puedes:

- Editar `index.md` para mejorar la descripción del proyecto o enlaces.
- Añadir nuevas páginas (por ejemplo, una página de “Ejercicios adicionales” o “Recursos”).
- Corregir enlaces rotos o mejorar la estructura de navegación.

Si haces cambios en la web:

- Intenta mantener una jerarquía clara de navegación (`nav_order` en el front matter).
- Procura que los textos sean breves y directos.
- Si enlazas al PDF, usa siempre la ruta actual, por ejemplo:

```markdown
[Descargar el libro en PDF]({{ "/assets/IA4SE.pdf" | relative_url }})
```

---

##8. Compilación del libro

Antes de enviar un PR con cambios en el contenido del libro, intenta comprobar que compila correctamente.

Desde la carpeta de fuentes:

```bash
cd latex/src
latexmk -pdf main.tex
```

- Si la compilación genera errores, intenta resolverlos.
- Si el error parece ajeno a tus cambios, indícalo en el PR (añadiendo el log relevante o una captura del mensaje).

El PDF resultante (`main.pdf`) se puede renombrar a `IA4SEbook.pdf` y copiar a `assets/` para actualizar la versión publicada.

En el futuro, puede haber un flujo automatizado (GitHub Actions) que compile el libro al hacer push o al crear un PR.

---

## 9. Issues, dudas y propuestas

Si no sabes cómo abordar un cambio, o quieres proponer algo grande (por ejemplo, un capítulo nuevo), es buena idea:

1. Abrir un **Issue** en GitHub.
2. Explicar:
   - qué problema ves o qué propuesta tienes,
   - por qué crees que es útil,
   - una idea aproximada de la solución (si la tienes).

Esto permite discutir la idea antes de invertir mucho tiempo en implementarla.

---

## 10. Licencia y reconocimiento


Este proyecto utiliza un esquema de doble licencia:

- **Código, scripts y configuración** (por ejemplo, workflows de CI, scripts de compilación, ficheros de configuración):
  - Licencia **MIT** (ver archivo `LICENSE`).
- **Contenido del libro** (texto de capítulos, ejercicios, ejemplos, figuras, etc. bajo `latex/` y carpetas relacionadas):
  - Licencia **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**  
    (ver archivo `LICENSE-content`).

Al enviar una contribución al repositorio, aceptas que:

1. Tus cambios se incorporen al proyecto bajo estas mismas licencias:
   - Código → MIT.
   - Contenido docente → CC BY-SA 4.0.
2. Tienes los derechos necesarios sobre el contenido que aportas (es original tuyo o reutilizado de acuerdo con su licencia).
3. No incluyes material de terceros con restricciones incompatibles con MIT o CC BY-SA 4.0.

Si tu contribución incluye contenido procedente de otras fuentes con licencia compatible, por favor:

- Indícalo claramente en el Pull Request (incluyendo la referencia y la licencia original).
- Asegúrate de que la atribución requerida por la licencia original queda reflejada en el texto o en la bibliografía correspondiente.

El reconocimiento a las personas contribuidoras (agradecimientos, menciones, etc.) se gestionará según lo descrito en este documento y en el README del proyecto.


### Reconocimiento

- Las contribuciones pequeñas (erratas, mejoras puntuales) se reconocerán en una sección de agradecimientos y/o en el historial del repositorio.
- En caso de contribuciones sustanciales (por ejemplo, capítulos completos, bloques importantes de ejercicios, redacción o reestructuración profunda), se podrá discutir:
  - reconocimiento más destacado,
  - mención explícita en el libro,
  - o, en su caso, criterios para coautoría en futuras ediciones.

Si crees que tu contribución entra en esta categoría, coméntalo en el PR o en un Issue para poder tratarlo explícitamente.

---

## 11. Código de conducta

Este proyecto se rige por el archivo `CODE_OF_CONDUCT.md`.  
En resumen:

- Respeta a las demás personas colaboradoras.
- Evita lenguaje ofensivo o discriminatorio.
- En caso de conflicto, intenta resolverlo con calma y, si es necesario, contacta con la persona mantenedora del proyecto.

Gracias de nuevo por tu interés en mejorar **IA4SEbook**.  
Tus contribuciones ayudan a que el material docente abierto sea más útil, riguroso y accesible para toda la comunidad.







