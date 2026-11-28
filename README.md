# Último Bus

**Planifica cómo volver a casa al terminar un turno nocturno en Mallorca y compara opciones de transporte en segundos.**

## La ficha del reto

1. **Qué es:** una demo web para comparar alternativas de vuelta a casa después de un turno nocturno.
2. **A quién ayuda:** a una trabajadora de hostelería que termina a las 23:30 en Santa Catalina y vive en Inca.
3. **Qué problema tiene:** al salir tarde, necesita saber si puede volver sin pagar por su cuenta un taxi caro ni confiar en un horario que no ha podido comprobar.
4. **Qué he construido y cómo se usa:** una página responsive sin registro. Cambia origen, destino, fin de turno y número de personas; pulsa **Encontrar mi ruta** y filtra los resultados por trayecto compartido, transporte público o taxi.
5. **Qué mejora:** en el ejemplo precargado, compartir se estima en **4 € por persona frente a 45 € por un taxi individual**: una diferencia ilustrativa de **41 € por vuelta**. La demo hace visible esa comparación y recalcula la hora de salida (15 minutos después del turno). No es un ahorro medido en viajes reales.
6. **Qué es simulado o aún no funciona:** todos los horarios, precios, duración, plazas y trayectos son datos de demostración. No consulta operadores ni tráfico, no verifica el último bus, no encuentra compañeros reales, no confirma plazas ni permite reservar o pagar. El ahorro es una comparación entre esos valores ficticios, no un resultado garantizado.
7. **Cómo probarlo:** abre la [demo en GitHub Pages](https://gabymarinmkt.github.io/ultimo-bus-mallorca/) o `index.html` en un navegador moderno. El caso inicial Santa Catalina → Inca, turno 23:30, está precargado para enseñar el resultado sin escribir nada.

## Demo de 30 segundos

1. Pulsa **Encontrar mi ruta** con el ejemplo precargado.
2. Señala la hora de salida estimada (23:45), las tres alternativas y el ahorro de ejemplo (41 €).
3. Pulsa **Público** y después **Todas** para mostrar que los filtros funcionan.
4. Cambia el destino o la hora y vuelve a buscar: los resultados y la hora se actualizan.
5. Cierra recordando que la demo calcula y compara; no ofrece horarios reales ni viajes confirmados.

## Ejecución local

No requiere instalación, servidor, cuenta ni API: abre `index.html` directamente. La [demo pública](https://gabymarinmkt.github.io/ultimo-bus-mallorca/) se publica automáticamente desde la rama `main` con GitHub Actions y GitHub Pages.

## Alcance

Prototipo conceptual creado para explorar una barrera de movilidad cotidiana: volver a casa al terminar un turno cuando las alternativas pueden ser limitadas o caras. La necesidad y el ahorro deben validarse con residentes y datos reales antes de presentar el servicio como disponible.
