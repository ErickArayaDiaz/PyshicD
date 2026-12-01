# PysicD

Motor de físicas 2D hecho desde cero en C++. Cuerpos circulares que caen por gravedad, chocan y rebotan según su material, dentro de escenas con barreras, y que se pueden crear con el mouse.

Proyecto creado con el objetivo de programar en C++ y desarrollar un motor de físicas simple, como una forma de familiarizarme y prepararme para una asignatura.

> **Estado:** prototipo funcional (prueba de concepto). Probado únicamente en un equipo con Windows. En Linux no se ha probado; ver la sección [Linux](#7-linux-sugerencia-no-probada).

---

## Contenido

1. [Estructura del repositorio](#1-estructura-del-repositorio)
2. [Usar los ejecutables incluidos (Windows)](#2-usar-los-ejecutables-incluidos-windows)
3. [Controles de `pysicd.exe`](#3-controles-de-pysicdexe)
4. [Instalar lo necesario para compilar y editar (Windows)](#4-instalar-lo-necesario-para-compilar-y-editar-windows)
5. [Compilar](#5-compilar)
6. [Pruebas](#6-pruebas)
7. [Linux (sugerencia, no probada)](#7-linux-sugerencia-no-probada)
8. [Alcance y limitaciones conocidas](#8-alcance-y-limitaciones-conocidas)
9. [Uso de IA en el desarrollo](#9-uso-de-ia-en-el-desarrollo)
10. [Referencias](#10-referencias)

---

## 1. Estructura del repositorio

```
PysicD/
├── app/
│   └── Main3.cpp          Programa principal (pysicd)
├── demos/
│   ├── Main.cpp           Demo 1: cuerpos cayendo sobre un suelo estático
│   └── Main2.cpp          Demo 2: caja y anillo con cuerpos aleatorios (10 s)
├── src/
│   ├── math/              Vector2.h, Constants.h (solo matemática básica)
│   ├── physics/           RigidBody, World, Integrator, CollisionDetector,
│   │                      CollisionResolver, Contact, Config, MaterialTable
│   ├── render/            Renderer (única capa que usa SFML)
│   └── scenes/            Scenes (caja, anillo, cuenco y rampas)
├── tests/
│   └── Test.cpp           Pruebas numéricas, sin ventana
├── build/                 Salida de la compilación (ver abajo)
├── CMakeLists.txt
└── README.md
```

Las dependencias entre capas van en un solo sentido:

```
math  <-  physics  <-  scenes
                   <-  render (+ SFML)
```

El núcleo (`math`, `physics`, `scenes`) no usa SFML. Solo `render` y los programas principales la usan.

### Qué se versiona de `build/`

El `.gitignore` ignora todo el contenido de `build/` **excepto los `.exe`**:

```
/build/*
!/build/*.exe
```

Por eso, al clonar el repositorio ya tienes los ejecutables compilados en `build/`, pero no los archivos intermedios de CMake. También se ignoran `.vscode/`, `.tests/`, `.test2/` y `.test3/`.

> Los `.exe` son binarios de Windows. Si modificas el código, tienes que volver a compilar (sección 5) para que reflejen tus cambios.

---

## 2. Usar los ejecutables incluidos (Windows)

Los ejecutables están en `build/`. Se pueden abrir con doble clic o desde una terminal (PowerShell) en la carpeta del proyecto:

| Ejecutable | Qué hace | Cómo usarlo |
|---|---|---|
| `build\pysicd.exe` | **Programa principal.** Escenas, creación de cuerpos con el mouse, pausa, cámara lenta y ayuda. | Abrir y usar los controles de la sección 3. Se cierra con `Esc` o con la `X`. |
| `build\pysicd_caida.exe` | Demo 1: cuerpos de distintos materiales cayendo sobre un suelo estático. | Solo se mira; se cierra con la `X` de la ventana. |
| `build\pysicd_escenas.exe` | Demo 2: 10 s con una caja y luego un anillo, con 15 cuerpos aleatorios. | Se cierra sola a los 10 s. |
| `build\pysicd_tests.exe` | Pruebas numéricas de la física, **sin ventana**. | Ejecutar en una terminal; imprime las comprobaciones y termina con código 0 si todo pasa. |

Ejemplo desde PowerShell:

```powershell
.\build\pysicd.exe
.\build\pysicd_tests.exe
```

Cosas que conviene saber:

- **`pysicd.exe` no abre una consola** (está compilado como aplicación de ventana). Para ver lo que pasa, usa el **título de la ventana**, que funciona como panel de estado (ver sección 3).
- Las otras tres demos y las pruebas sí son aplicaciones de consola, y ahí aparecen mensajes. Los avisos `Aviso: masa <= 0, cuerpo N pasa a estatico` son **esperados**: aparecen cada vez que se crea un cuerpo estático (paredes y suelos), porque su densidad es 0.
- `pysicd.exe` se enlaza de forma estática con el runtime de MinGW, así que en principio no necesita DLLs adicionales. Los otros tres ejecutables **no** se enlazan así: en un equipo sin MinGW instalado podrían pedir `libstdc++-6.dll`, `libgcc_s_seh-1.dll` o `libwinpthread-1.dll`.
- El panel de ayuda (tecla `H`) carga la fuente `C:/Windows/Fonts/arial.ttf`. Si ese archivo no existe, el programa funciona igual, pero sin ayuda ni botón `?`.
- **Estos ejecutables solo se han probado en el equipo donde se desarrolló.** No se han probado en otro equipo.

---

## 3. Controles de `pysicd.exe`

| Entrada | Acción |
|---|---|
| `F1`, `F2`, `F3`, `F4` | Cargar la escena **Caja**, **Anillo**, **Cuenco** o **Rampas** |
| `R` | Reiniciar la escena actual |
| Clic izquierdo | Crear un cuerpo en esa posición |
| Rueda del mouse | Cambiar el radio del cuerpo a crear (de 8 a 40) |
| `1`, `2`, `3`, `4`, `5` | Material: agua, vapor, piedra, goma o estático |
| `Espacio` | Pausar o reanudar |
| `N` | En pausa, avanzar exactamente un paso |
| `Z` / `X` | Cámara lenta más lenta / más rápida (1x, 0,5x, 0,25x, 0,1x) |
| `H` o botón `?` (arriba a la derecha) | Mostrar u ocultar la ayuda. La simulación queda en pausa mientras está abierta |
| `Esc` | Cerrar la ayuda; si ya está cerrada, salir |

Al mover el mouse aparece un círculo de vista previa con el tamaño del cuerpo a crear. Se pone **rojo** cuando no se puede crear (hay solapamiento o se alcanzó el límite de 200 cuerpos dinámicos o 600 en total). Los cuerpos que salen de la ventana (más un margen de 200 px) se eliminan solos.

El **título de la ventana** muestra el estado:

```
Caja | corriendo x1 | FPS: 60 | agua r=16 | Pasos(max): 1 | Total: ... | Acc: ... | Sim: ... | Din: ... | Elim: ...
```

| Campo | Significado |
|---|---|
| escena, `corriendo`/`PAUSA`/`AYUDA`, `xN` | Escena actual, estado y escala de tiempo |
| `FPS` | Cuadros por segundo de la ventana (el límite está fijado en 60) |
| material y `r` | Material y radio del próximo cuerpo |
| `Pasos(max)` | Máximo de pasos de física por cuadro desde la última actualización del título |
| `Total`, `Sim` | Pasos de física ejecutados y tiempo simulado en segundos |
| `Din`, `Elim` | Cuerpos dinámicos presentes y cuerpos eliminados por salir de la zona |

---

## 4. Instalar lo necesario para compilar y editar (Windows)

Solo necesitas esto si quieres **modificar el código o recompilar**. Para usar los `.exe` incluidos no hace falta instalar nada (ver las salvedades de la sección 2).

### Herramientas

| Herramienta | Para qué | Versión usada |
|---|---|---|
| **Compilador C++17** | Compilar el proyecto. Con MinGW-w64 (`g++` y `mingw32-make`) | MinGW-w64 |
| **CMake** | Generar los archivos de compilación | 3.20 o superior (requerido por el `CMakeLists.txt`) |
| **SFML 3** | Ventana y dibujo. Debe estar compilada de forma **estática** | 3.1.0 |
| **Git** | Clonar el repositorio | cualquiera |
| **Editor de texto** | Editar el código | **a gusto del usuario** |

Opciones para obtener el compilador: [MSYS2](https://www.msys2.org/) o [WinLibs](https://winlibs.com/). Asegúrate de que `g++`, `mingw32-make` y `cmake` estén en el `PATH` (compruébalo con `g++ --version`, `mingw32-make --version` y `cmake --version`).

El editor es libre: sirve cualquiera que abra archivos de texto. El proyecto se desarrolló con **Visual Studio Code**; si lo usas, las extensiones *C/C++* y *CMake Tools* ayudan con el autocompletado y la compilación.

### SFML en modo estático

El `CMakeLists.txt` le pide a CMake una SFML **estática** (`SFML_STATIC_LIBRARIES TRUE`, que corresponde a los archivos `libsfml-*-s.a`) y busca solo el componente `Graphics`. Una forma de obtenerla es compilarla tú desde el código fuente. Ejemplo (PowerShell, con MinGW-w64 en el `PATH`):

```powershell
git clone https://github.com/SFML/SFML.git
cd SFML
git checkout 3.1.0        # o la versión 3.x que prefieras
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release `
      -DBUILD_SHARED_LIBS=OFF -DCMAKE_INSTALL_PREFIX=C:/libs/SFML-install
cmake --build build
cmake --install build
```

Con eso SFML queda instalada en `C:/libs/SFML-install` (la ruta que se usa en los comandos de compilación de este README; puedes elegir otra). Revisa la [documentación oficial de SFML](https://www.sfml-dev.org/) si algún paso cambia en tu versión.

---

## 5. Compilar

Desde la carpeta del proyecto:

```powershell
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=C:/libs/SFML-install
cmake --build build
```

Si instalaste SFML en otra carpeta, cambia el valor de `CMAKE_PREFIX_PATH`.

Se generan en `build/`: `pysicd.exe`, `pysicd_caida.exe`, `pysicd_escenas.exe` y `pysicd_tests.exe`, además de las bibliotecas intermedias (`libpysicd_physics.a`, `libpysicd_scenes.a` y `libpysicd_render.a`). Después de cambiar el código basta con volver a ejecutar `cmake --build build`.

> **Nota:** CMake necesita encontrar SFML incluso para compilar `pysicd_tests`, porque la búsqueda está al principio del `CMakeLists.txt`, aunque las pruebas no la usen.

---

## 6. Pruebas

`pysicd_tests` comprueba la física contra fórmulas cerradas, sin ventana:

1. Caída libre (Euler semi-implícito)
2. Un cuerpo estático no se mueve
3. La caída no depende de la masa ni del radio
4. El vapor sube (`gravityScale` negativo)
5. Rebote de una pelota de goma sobre un cuerpo estático (restitución del contacto = mínimo de las dos)

Se ejecutan de dos formas:

```powershell
.\build\pysicd_tests.exe                   # muestra cada comprobación
ctest --test-dir build --output-on-failure # solo indica si pasó o falló
```

La salida termina en `Resultado: TODO OK (0 fallo(s))` y el programa devuelve 0 si todo pasa, o 1 si hay fallos.

---

## 7. Linux (sugerencia, no probada)

> **Aviso:** esta sección es solo una sugerencia. **El proyecto no se ha probado en Linux.** Los pasos son los que se esperarían según cómo está configurado el `CMakeLists.txt`, y pueden requerir ajustes.

**Los `.exe` del repositorio no funcionan en Linux.** Hay que compilar el proyecto.

### 1) Herramientas y librerías del sistema

En Debian o Ubuntu (en otras distribuciones los nombres de los paquetes cambian):

```bash
sudo apt update
sudo apt install build-essential cmake git \
  libx11-dev libxrandr-dev libxcursor-dev libxi-dev \
  libudev-dev libgl1-mesa-dev libfreetype-dev
```

### 2) SFML 3

El proyecto necesita **SFML 3**. Muchos repositorios de distribuciones todavía traen la 2.x, así que lo más seguro es compilarla desde el código fuente. Como el `CMakeLists.txt` pide SFML estática, hay que compilarla con `BUILD_SHARED_LIBS=OFF`:

```bash
git clone https://github.com/SFML/SFML.git
cd SFML
git checkout 3.1.0        # o la versión 3.x que prefieras
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_SHARED_LIBS=OFF \
      -DSFML_BUILD_AUDIO=OFF -DSFML_BUILD_NETWORK=OFF \
      -DCMAKE_INSTALL_PREFIX=$HOME/libs/SFML-install
cmake --build build -j
cmake --install build
cd ..
```

(Desactivar audio y red evita instalar librerías que este proyecto no usa.)

### 3) Compilar y ejecutar PysicD

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=$HOME/libs/SFML-install
cmake --build build -j
./build/pysicd
./build/pysicd_tests
```

En Linux los ejecutables no llevan la extensión `.exe`. Se necesita una sesión gráfica (X11 o XWayland) para abrir la ventana.

### Posibles problemas

- **Errores al enlazar SFML estática:** puede faltar alguna librería de desarrollo del sistema. Como alternativa, compila SFML de forma dinámica (sin `-DBUILD_SHARED_LIBS=OFF`) y borra o comenta la línea `set(SFML_STATIC_LIBRARIES TRUE)` del `CMakeLists.txt`.
- **No aparece el panel de ayuda:** el código busca la fuente en `C:/Windows/Fonts/arial.ttf`, una ruta de Windows. En Linux el programa funciona igual, pero sin ayuda. Para activarla habría que cambiar esa ruta en `app/Main3.cpp` por la de una fuente instalada en el sistema.
- **Los `.exe` del repositorio ocupan espacio en `build/`:** no estorban a la compilación, pero se pueden ignorar.

---

## 8. Alcance y limitaciones conocidas

**Incluye:** cuerpos circulares, gravedad con factor por cuerpo, integración Euler semi-implícito con paso fijo (1/60 s), colisiones círculo-círculo con impulso y restitución por material, corrección de posición, cinco materiales (agua, vapor, piedra, goma y estático), cuatro escenas y el programa principal con controles.

**Fuera de alcance:** 3D, polígonos, fluidos, fricción avanzada y la fase 5 (calor, condensación y evaporación).

**Limitaciones:**

- No hay detección continua de colisión: un cuerpo muy rápido puede atravesar una barrera. Las paredes se hacen con círculos estáticos gruesos para reducir el problema.
- La detección compara todos los pares de cuerpos (O(n²)), incluidos los círculos de las paredes.
- El panel de ayuda usa una fuente de Windows (ver sección 2).
- Solo probado en un equipo con Windows.

---

## 9. Uso de IA en el desarrollo

Llegado cierto punto del desarrollo, pasé de realizar todo el trabajo por mi cuenta a apoyarme en herramientas de inteligencia artificial, como Anthropic Claude, para agilizar el proceso. Estas herramientas me permiten verificar que mis deducciones sean correctas antes de implementarlas en C++, comprobar que la sintaxis sea adecuada y asegurar que el desarrollo del proyecto mantenga una dirección coherente.

También utilizo herramientas integradas en Visual Studio Code, como GitHub Copilot en modo agente, para revisar el código, comprobar su correcto funcionamiento y generar pruebas de estrés, junto con sus respectivos resultados.

Casi todo el código lo escribí yo. La IA intervino sobre todo en refactorizaciones con el código ya completo, cuando hacía falta una línea para que funcionara bien o un módulo se necesitaba en otro lugar.

---

## 10. Referencias

- Gaul, R. (2013). *How to Create a Custom 2D Physics Engine: The Basics and Impulse Resolution*. Envato Tuts+. <https://code.tutsplus.com/how-to-create-a-custom-2d-physics-engine-the-basics-and-impulse-resolution--gamedev-6331t>
- SFML (Simple and Fast Multimedia Library). <https://www.sfml-dev.org/>
- CMake. <https://cmake.org/>
