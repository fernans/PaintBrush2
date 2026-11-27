# PaintBrush2

PaintBrush2 is a full-screen interactive drawing application built in ActionScript 3 with Adobe Flash CS5/CS5.5. It reads brushes, colors, backgrounds, murals, keyboard shortcuts and UI layout from `config.xml`, and supports freehand painting, erasing, border strokes, animated drips, grayscale transitions, saving captures and printing. The repository also includes the compiled SWF, legacy browser wrapper, Windows projector executables built with Northcode SWF Studio, bundled third-party SWC libraries and an export package.

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

For security reasons, some parts of the project may have been edited or removed.

## Requirements / How to run

- Language: ActionScript 3; authoring tool: Adobe Flash Professional CS5 / CS5.5; runtime: Adobe Flash Player 10+ (legacy).
- Source: open `PaintBrush.fla` in Flash and publish it to regenerate `PaintBrush.swf` (1024x768, 50 fps). Keep `config.xml` and `data/` next to the SWF.
- Browser: open `PaintBrush.html` in a browser with a legacy Flash Player plugin enabled.
- Windows: run `PaintBrush_NC.exe`, `PaintBrush_no_mural.exe`, `PaintBrush_muralSimple_NC.exe` or `PaintBrush_muralSimple_DEMO.exe` (projector builds made with Northcode SWF Studio).
- Third-party libraries (`as3corelib.swc`, `greensock.swc`, `coreAS3Definitions.swc`, `NorthcodeAS3Lib.swc`) are included in the repository.
- Shortcuts are configurable in `config.xml` (for example: `C` clear, `V` save, `B` border, `G` drips, `H` grayscale, `Q/W/E/R` brushes, `A/S` erasers, `1`-`0` colors, `X/Z` backgrounds, `M/L` murals).
- Repository owner: Fernans.

## Disclaimer

The software is provided without any warranty of any kind; no liability is accepted for errors or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

---

# PaintBrush2 (Español)

PaintBrush2 es una aplicación de dibujo interactiva a pantalla completa creada en ActionScript 3 con Adobe Flash CS5/CS5.5. Lee pinceles, colores, fondos, murales, atajos de teclado y disposición de la interfaz desde `config.xml`, y permite pintar a mano alzada, borrar, dibujar bordes, gotas animadas, transiciones a escala de grises, guardar capturas e imprimir. El repositorio incluye también el SWF compilado, el envoltorio HTML heredado, ejecutables de Windows generados con Northcode SWF Studio, bibliotecas SWC de terceros incluidas y un paquete de exportación.

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas.

## Requisitos / Cómo ejecutar

- Lenguaje: ActionScript 3; herramienta de autoría: Adobe Flash Professional CS5 / CS5.5; entorno de ejecución: Adobe Flash Player 10+ (heredado).
- Código fuente: abre `PaintBrush.fla` en Flash y publica para regenerar `PaintBrush.swf` (1024x768, 50 fps). Mantén `config.xml` y `data/` junto al SWF.
- Navegador: abre `PaintBrush.html` en un navegador con el complemento heredado de Flash Player habilitado.
- Windows: ejecuta `PaintBrush_NC.exe`, `PaintBrush_no_mural.exe`, `PaintBrush_muralSimple_NC.exe` o `PaintBrush_muralSimple_DEMO.exe` (compilaciones projector creadas con Northcode SWF Studio).
- Las bibliotecas de terceros (`as3corelib.swc`, `greensock.swc`, `coreAS3Definitions.swc`, `NorthcodeAS3Lib.swc`) están incluidas en el repositorio.
- Los atajos se configuran en `config.xml` (por ejemplo: `C` borrar, `V` guardar, `B` borde, `G` gotas, `H` escala de grises, `Q/W/E/R` pinceles, `A/S` gomas, `1`-`0` colores, `X/Z` fondos, `M/L` murales).
- Propietario del repositorio: Fernans.

## Aviso

El software se proporciona sin ningún tipo de garantía; no se acepta responsabilidad por errores o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).
