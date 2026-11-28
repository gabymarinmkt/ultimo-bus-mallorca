# Último Bus

**Planifica cómo volver a casa al terminar un turno nocturno en Mallorca y compara opciones de transporte en segundos.**

## La ficha del reto

1. **Qué es:** una demo web para comparar alternativas de vuelta a casa después de un turno nocturno.
2. **A quién ayuda:** a una trabajadora de hostelería que termina a las 23:30 en Santa Catalina y vive en Inca.
3. **Qué problema tiene:** en el ejemplo de fin de semana, la trabajadora termina su turno después de la última salida del T1 y necesita una alternativa para volver a casa.
4. **Qué he construido y cómo se usa:** una página responsive sin registro. Cambia origen, destino, fin de turno y número de personas; pulsa **Encontrar mi ruta** y filtra los resultados por trayecto compartido, transporte público o taxi.
5. **Qué mejora:** el caso precargado ilustra una barrera horaria concreta. En el horario oficial de fin de semana de SFM, el último T1 de Palma a Inca sale a las **22:25** y llega a las **23:00**; quien termina turno a las 23:30 ya no lo alcanza. El viaje cuesta **0 € con Tarjeta Única o Intermodal en 2026**. Como alternativa hipotética, el modelo reparte un coche compartido de **41 € entre 4 plazas = 10,25 € por persona**; frente a un taxi individual ilustrativo de 45 €, la diferencia sería **34,75 € por persona**. No es un ahorro observado ni una plaza confirmada.
6. **Qué es simulado o aún no funciona:** el horario T1 y la gratuidad con tarjeta proceden de fuentes oficiales; el horario de fin de semana citado solo es vigente del **14/11/2026 al 17/01/2027**. La demo no consulta cambios en tiempo real ni adapta el horario a otros días. Los 41 € del coche compartido, sus cuatro plazas y los 45 € del taxi son supuestos sin cotización ni viaje real. No encuentra compañeros, confirma disponibilidad, calcula caminatas a la estación, reserva ni cobra. No se han hecho entrevistas a residentes: la relevancia del problema se apoya aquí en el horario publicado, pero aún debe validarse con trabajadores.
7. **Cómo probarlo:** abre la [demo en GitHub Pages](https://gabymarinmkt.github.io/ultimo-bus-mallorca/) o `index.html` en un navegador moderno. El caso inicial Santa Catalina → Inca, turno 23:30, está precargado para enseñar el resultado sin escribir nada.

## Demo de 30 segundos

1. Pulsa **Encontrar mi ruta** con el ejemplo precargado.
2. Señala que el último T1 sale a las 22:25 y llega a las 23:00: para un turno que termina a las 23:30, ya ha salido.
3. Explica la tarifa oficial de 0 € con Tarjeta Única/Intermodal en 2026 y el supuesto transparente del coche: 41 € ÷ 4 plazas = 10,25 € por persona.
4. Pulsa **Público** y después **Todas** para mostrar la comparación.
5. Cambia el destino o la hora y vuelve a buscar: la salida del coche simulado se actualiza. Para otro destino, el T1 aparece como no verificado.
6. Cierra diciendo que el horario citado tiene fechas de vigencia y que coche compartido/taxi no son ofertas confirmadas.

## Ejecución local

No requiere instalación, servidor, cuenta ni API: abre `index.html` directamente. La [demo pública](https://gabymarinmkt.github.io/ultimo-bus-mallorca/) se publica automáticamente desde la rama `main` con GitHub Actions y GitHub Pages.

## Fuentes oficiales usadas

- [SFM: horarios T1-T2-T3 de fin de semana, 14/11/2026–17/01/2027](https://www.trensfm.com/files/pdf/Horarios/Vigente/20261112_20261114_20270117_T1-T2-T3%20CAPS%20DE%20SETMANA.pdf). El T1 sale de Palma a las 22:25 y llega a Inca a las 23:00.
- [TIB: gratuidad del transporte público interurbano en 2026](https://www.tib.org/es/w/el-transport-p%C3%BAblic-interurb%C3%A0-mant%C3%A9-la-gratu%C3%AFtat-l-any-2026). La tarifa cero aplica al usar Tarjeta Única o Intermodal.
- [TIB: datos abiertos GTFS](https://www.tib.org/ca/sobre-ctm/portal-de-transparencia/dades-obertes), con licencia CC BY 4.0. Este prototipo aún no procesa el GTFS en vivo.

## Alcance

Prototipo creado para explorar cómo volver a casa después de un turno nocturno. El horario oficial demuestra que, en este ejemplo de fin de semana, el último tren sale antes de que termine el turno. La disponibilidad y el coste del coche compartido siguen siendo hipótesis; hay que validarlos con residentes antes de presentar el servicio como disponible.
