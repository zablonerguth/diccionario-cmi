# V2027-DICCIONARIO

Catálogo PÚBLICO de fichas nuevas para la App del Código Maestro: las afecciones de «¿Qué quiere decirte tu afección?»
(Zona de Afecciones) y las tradiciones de cada país de Cumpleaños y Aniversarios. Se publica como página (GitHub Pages)
en `fichas.json`. Cada vez que la App se abre con internet, lo lee y suma a su diccionario y a sus tradiciones las fichas
que todavía no tiene. Sin internet, la App se queda con lo que ya trae.

REGLAS DE ESTE REPOSITORIO
- Lleva SOLO fichas: texto general sobre una afección o sobre las tradiciones de un país. Nunca un nombre, un folio, una
  solicitud, un pago ni ningún dato de nadie.
- Nada viaja de la App hacia aquí: la App solo lee. Nadie sabe quién leyó ni qué buscó.
- Lo actualiza la fábrica cuando escribe fichas nuevas (las sesiones del diccionario y, más adelante, su tarea
  automática). Cada ficha ya está escrita, revisada y probada en la fábrica antes de llegar aquí.
- La App toma este archivo como texto, nunca como código, y no lo usa si su forma no es la esperada o si pasa de su
  tope de tamaño.

FORMA DE `fichas.json`
- `version`: número de la forma del archivo (hoy 1).
- `actualizado`: fecha de la última publicación (AAAA-MM-DD).
- `afecciones`: lista de fichas, cada una con `n` (nombre), `a` (alias de búsqueda), `f` (frase), `c` (conflicto),
  `p` (preguntas) y `x` (lo que puede ayudar), la misma forma del diccionario que ya viaja en la App.
- `tradiciones`: lista de fichas de país. Su forma la fija la fábrica (FORMULAS 1.12-OCTIES) el día que entre la primera.
- `z` (opcional) en una ficha: su zona del cuerpo.

EL TOPE: la App descarta el archivo entero si pasa de 100 KB, y las Apps ya entregadas llevan ese tope fijo. Por eso va una
ficha por línea, sin espacios de más. Antes de agregar, se mide; si no cabe, salen las fichas más antiguas que toda App que
lee este catálogo ya trae.
