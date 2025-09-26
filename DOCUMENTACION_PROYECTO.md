
# Proyecto Integrador – MVP (tkinter)

Este documento describe la arquitectura, funcionamiento y puntos de extensión de la aplicación de escritorio construida con **Python 3.x** y **tkinter**. Incluye una guía de ejecución, dependencias, explicación de cada módulo/ventana y recomendaciones de mejora.

---

## 1) Visión general

La app es un *MVP* con una ventana principal que actúa como **hub** para abrir distintas ventanas de demostración: **Home**, **Formulario**, **Lista (CRUD básico)**, **Tabla (Treeview)** y **Canvas (Dibujo)**.  
Cada ventana está implementada en un módulo separado y se abre como `tk.Toplevel` para mantener la ventana raíz (`Tk`) siempre disponible.

---

## 2) Estructura de archivos sugerida del repositorio

> Nota: Los módulos importan como `from app.win_... import ...`, por lo que se recomienda ubicar los archivos de ventanas dentro de un paquete `app/` con `__init__.py`.

```
repo/
├─ main.py
├─ app/
│  ├─ __init__.py         # (vacío, solo para marcar paquete)
│  ├─ win_home.py         # Ventana de bienvenida
│  ├─ win_form.py         # Formulario con validación y guardado a .txt
│  ├─ win_list.py         # Lista con CRUD básico en memoria
│  ├─ win_table.py        # Tabla (Treeview) con carga desde CSV
│  └─ win_canvas.py       # Dibujo básico en Canvas
└─ data/
   └─ sample.csv          # Datos de ejemplo para la tabla
```

Si prefieres no usar el paquete `app/`, tendrás que ajustar los `import` en `main.py` o mover los archivos a dicho paquete.

---

## 3) Requisitos y ejecución

- **Python**: 3.8 o superior recomendado.
- **Dependencias**: Solo librerías estándar (`tkinter`, `csv`, `pathlib`). En Windows y Linux, `tkinter` suele venir con Python; en algunas distros de Linux podría requerir instalación del paquete `python3-tk`.

**Ejecutar:**

```bash
python main.py
```

> La ventana principal mostrará botones para abrir cada demo. Cada demo se abre en una ventana secundaria y puede cerrarse sin salir de la app principal.

---

## 4) Explicación de módulos

### 4.1 `main.py`
- Crea la **ventana raíz** (`Tk`) con título y tamaño fijo.
- Construye un `ttk.Frame` y un conjunto de **botones** que invocan a las funciones `open_win_*` de cada módulo de ventana.
- Estructura tipo *launcher*: facilita navegar entre demos.
- Llama a `root.mainloop()` para iniciar el bucle de eventos.

### 4.2 `app/win_home.py`
- Abre un `Toplevel` “Home / Bienvenida”.
- Muestra etiquetas con mensaje de bienvenida.
- Botón “Mostrar mensaje” que dispara `messagebox.showinfo(...)`.
- Botón “Cerrar” para destruir solo esa ventana.

**Casos de uso**: Mensajes de estado, *onboarding*, ayudas rápidas.

### 4.3 `app/win_form.py`
- Abre un `Toplevel` “Formulario” con dos campos: **Nombre** y **Edad**.
- Incluye **validación**: 
  - Nombre no vacío.
  - Edad numérica (entero).
- Al guardar, lanza un `filedialog.asksaveasfilename` y escribe un `.txt` con el contenido:
  ```text
  Nombre: <nombre>
  Edad: <edad>
  ```
- Mensajes de error/información con `messagebox`.
- Botón “Cerrar”.

**Casos de uso**: Captura simple de datos, prototipo de persistencia local.

### 4.4 `app/win_list.py`
- Abre un `Toplevel` “Lista (CRUD básico)”.
- Usa `tk.Listbox` para almacenar **ítems en memoria**.
- **Acciones**:
  - **Agregar**: inserta el texto del `Entry` si no está vacío.
  - **Eliminar seleccionado**: borra el ítem marcado.
  - **Limpiar**: vacía la lista completa.
- Varios `ttk.Button` invocan estas acciones.

**Casos de uso**: Prototipo CRUD en memoria, pruebas de interacción básica.

### 4.5 `app/win_table.py`
- Abre un `Toplevel` “Tabla (Treeview)”.
- Crea un `ttk.Treeview` con columnas: **nombre**, **valor1**, **valor2**.
- Ajusta encabezados y ancho/centrado.
- Carga datos desde `data/sample.csv` usando `csv.DictReader`.  
  - La ruta se calcula con `Path(__file__).resolve().parents[2] / "data" / "sample.csv"`.  
  - Si el archivo **no existe**, muestra un **warning** y **no** llena la tabla.
- Botón “Cerrar”.

**Formato esperado del CSV** (encabezados **obligatorios**):
```csv
nombre,valor1,valor2
Elemento A,10,20
Elemento B,30,15
```

**Casos de uso**: Visualización tabular básica, lectura rápida de datasets pequeños.

### 4.6 `app/win_canvas.py`
- Abre un `Toplevel` “Canvas (Dibujo)”.
- Crea un `tk.Canvas` (fondo blanco) y dibuja ejemplos:
  - **Rectángulo** con borde.
  - **Óvalo** con relleno.
  - **Línea** con grosor.
  - **Texto** con fuente en negritas.
- Botón “Cerrar”.

**Casos de uso**: Demos de gráficos 2D, *sketching* de formas, señalización visual.

---

## 5) Flujo de eventos y consideraciones de UI

- Todas las ventanas hijas se crean con `tk.Toplevel(parent)` para que sean **independientes** sin bloquear la raíz.
- Se usan `ttk` widgets para un **look** más nativo.
- `grid` vs `pack`:  
  - Se usa `grid` en formularios/tablas para mejor control de layout.  
  - Se usa `pack` en la ventana principal y en canvas por simplicidad.
- **Mensajería**: `messagebox` para errores/avisos/confirmaciones.

---

## 6) Buenas prácticas y mejoras sugeridas

1. **Estructura de paquete**: mantener los módulos dentro de `app/` y añadir `__init__.py`.
2. **Tipado y linters**: añadir anotaciones de tipos, `ruff/flake8` y `mypy` para calidad.
3. **Gestión de estado**: extraer lógica (ej. validación/formato) a funciones testeables.
4. **Persistencia**: para `win_list.py`, opcionalmente serializar a JSON/CSV.
5. **Rutas robustas**: en `win_table.py`, parametrizar la ruta del CSV (por ejemplo, usar variable de entorno o diálogo de archivo).
6. **Internacionalización**: centralizar textos (constantes/strings) para fácil traducción.
7. **Temas y estilo**: aplicar un `ttk.Style()` global (fuentes/espaciados coherentes).
8. **Pruebas**: tests de lógica (no UI) con `pytest`.
9. **Empaquetado**: generar ejecutable con `pyinstaller` para distribución sin Python.

---

## 7) Problemas comunes (troubleshooting)

- **`ModuleNotFoundError: No module named 'app'`**  
  Asegúrate de que existe el paquete `app/` (con `__init__.py`) y que `main.py` se ejecuta desde la raíz del repo.

- **No carga el CSV en la tabla**  
  Verifica que `data/sample.csv` existe y contiene los encabezados `nombre,valor1,valor2`. Revisa la ruta relativa.

- **No existe tkinter**  
  En algunas distros de Linux instala `python3-tk`. En Windows/Mac suele venir con Python.

---

## 8) Licencia y autoría

Ajusta aquí la licencia (ej. MIT) y la autoría del proyecto.

---

## 9) Changelog (opcional)

- v0.1.0 – Estructura inicial del MVP con 5 ventanas demo.
