# AstralMC Clicker

Autoclicker oficial del servidor **AstralMC** (`Astralmc.cc`) para Minecraft Java en Windows.

🌐 **Página:** https://lockfilement.github.io/Clicker/
⬇️ **Descarga:** [AstralClicker.exe](https://github.com/lockfilement/Clicker/releases/latest/download/AstralClicker.exe)

## Qué hace (y qué no)

Es un autoclicker **limitado**, hecho para cumplir las reglas del servidor. Aparte del clicker solo tiene Sprint.

- **Solo clic izquierdo**, y solo mientras mantienes pulsado el botón del ratón.
- **Máximo 16 CPS**, siempre. El slider va de 1.0 a 16.0 CPS y además hay un límite duro: nunca más de 16 clics (contando tu clic real) en cualquier segundo.
- **Aleatoriedad fija** de ±0.5 CPS por clic.
- **Solo funciona con Minecraft enfocado** (ventana del juego o proceso `javaw.exe`/`java.exe`).
- **No clica en menús**: inventario, cofres, aldeanos, chat… se bloquea automáticamente.
- **Break blocks** (activado por defecto): con la cámara quieta mantiene el clic pulsado para romper el bloque; al moverla clica normal.
- **Sprint** (desactivado por defecto): al caminar con W toca Ctrl izquierdo para activar el sprint.
- **Click on inventory no está permitido**: en AstralMC el autoclick en inventarios (refill de pociones) es baneable. Solo PvP.
- **Whitelisted hotbar slots**: eliges en qué slots de la hotbar (1–9) funciona. El slot se sigue con las teclas 1–9 y la rueda del ratón.
- **Enabled** + **Bind**: se activa con la casilla o con una **tecla que tú eliges**.

Lo que **no** tiene: reach, aim, macros, inyección en el juego, conexión a internet, escritura de archivos ni cambios en el registro. Es un único archivo de código fuente (`AstralMC_Clicker.cpp`) que puedes revisar.

## Uso

1. Abre `AstralClicker.exe`.
2. Pulsa **Bind** y elige la tecla de activación (Esc = ninguna).
3. Ajusta los **clicks per second** y marca los **slots de la hotbar** donde quieres que funcione.
4. Con Minecraft enfocado, pulsa la tecla (o marca **Enabled**) y mantén el clic izquierdo.
5. Al abrirlo empieza en el slot 1: si no coincide con el juego, pulsa un número para sincronizarlo.

> Windows SmartScreen puede avisar porque el .exe no está firmado. Pulsa "Más información" → "Ejecutar de todas formas".

## Verificación

El `.exe` de la Release se compiló directamente desde `AstralMC_Clicker.cpp` de este repositorio. El SHA-256 está en las notas de la Release.

Compilarlo tú mismo (MinGW-w64 / MSYS2 UCRT64):

```bash
g++ -std=c++17 -O2 -s -municode -mwindows -static -static-libgcc -static-libstdc++ AstralMC_Clicker.cpp -o AstralClicker.exe -lcomctl32 -lwinmm -luxtheme -lgdiplus -luser32 -lgdi32
```
