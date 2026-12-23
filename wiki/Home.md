# Artemis · Plataforma de dos configuraciones

La pregunta de diseño fue qué elementos pueden conservarse al cambiar de mini sumo a soccer. La revisión 10.0 reúne los dos ensambles en el mismo [paquete de SolidWorks](../mechanical/Artemis-10.0-SolidWorks.zip). Los nombres originales preservan las referencias entre piezas.

## Qué comparar

| Grupo | Piezas del archivo | Inspección propuesta |
| --- | --- | --- |
| Estructura | Base inferior, base media y tapa | Ubicación de las fijaciones y altura disponible |
| Tracción | Base de motores, DC CoreMotor y rueda | Eje de las ruedas y separación con la armadura |
| Volumen interior | Batería y PCB Vortex2 | Espacio para extraer la batería y conectar el cableado |
| Frente | Una pieza de sumo y dos opciones de soccer | Posición del borde respecto al piso y punto inicial de contacto |

## Cómo revisar el conjunto

1. Descomprime los [14 archivos](../mechanical/parts.txt) juntos. Abre primero `Assem_MarkMark10.0.SLDASM`.
2. Localiza `Base_delantera_Mark10.0_sumo.SLDPRT` y observa su posición respecto al eje motriz.
3. Abre `Assem_MarkMark10.0_Soccer.SLDASM`. Comprueba en el árbol de operaciones cuál de las dos piezas de soccer está activa antes de seleccionar una para fabricar.
4. En ambas vistas, usa el mismo plano de piso y el mismo eje de ruedas. Compara altura libre, saliente frontal, anclajes e interferencias. Registra cualquier referencia que no se resuelva de forma local.

Las dos vistas son miniaturas guardadas del CAD. El cambio de frente se documenta como concepto. Faltan la comprobación de montaje real y las pruebas de manejo del balón. No se asignó a Artemis el programa de otro robot de soccer solo por compartir componentes.

[Volver al proyecto](../README.md) · [Serie Mark](https://github.com/marcoguereca/TITAN-MiniSumo/blob/main/wiki/Serie-Mark.md)
