# Reto 60 días

App web para seguir un reto personal de hábitos y salud durante 60 días.
En español, pensada para el teléfono, se instala como aplicación y funciona sin internet.

## Qué hace

- **Hábitos con un toque.** Un toque los marca en verde, otro los desmarca.
- **Agua por vasos.** Cada toque suma 0,5 L hasta la meta diaria, con botón para restar
  y botón de "Completé la meta". La meta se cambia en Ajustes.
- **Calificación del día** de 0 a 100 en un anillo. Todos los hábitos pesan igual y el
  agua suma de forma parcial.
- **Progreso del periodo:** promedio, racha de días al 100 %, total de días perfectos,
  calendario de 60 casillas con colores y barras de cumplimiento por hábito.
- **Hábitos editables**, con duración opcional en días (por ejemplo, un suplemento solo
  por 15 días, que muestra "Día 3 de 15" y desaparece solo al terminar).
- **Copia de seguridad** en texto, para pasar el progreso a otro teléfono.

## Instalar en Android

1. Abre la página en **Chrome**.
2. Toca los tres puntos **⋮** arriba a la derecha.
3. Elige **"Instalar aplicación"** o **"Añadir a pantalla principal"**.

## Instalar en iPhone

1. Abre la página en **Safari**.
2. Toca el botón **Compartir**.
3. Elige **"Añadir a pantalla de inicio"**.

## Dónde se guardan los datos

Todo se guarda en el propio teléfono (`localStorage`). No hay cuentas, ni servidor, ni
datos que salgan del dispositivo. Por eso conviene usar **Ajustes → Copiar mi progreso**
de vez en cuando: ese texto es el respaldo, y se restaura pegándolo en "Restaurar desde
una copia".

Borrar los datos de navegación de Chrome o usar modo incógnito borra el progreso.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La app completa: interfaz, lógica y estilos |
| `manifest.webmanifest` | Nombre, icono y modo pantalla completa al instalar |
| `sw.js` | Service worker: permite abrirla sin internet |
| `icon-*.png` | Iconos de la app |

Al cambiar `index.html`, sube el número de versión en `CACHE` dentro de `sw.js`
para que los teléfonos ya instalados reciban la actualización.
