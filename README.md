# HUEVO — Una vida por descubrir

Juego original de incubación y cuidado de un huevo misterioso.

## Reglas centrales
- Se elige únicamente el aspecto del huevo; la criatura permanece oculta hasta el nacimiento.
- Cada incubación dura 72 horas reales y consecutivas desde el instante de inicio.
- El progreso y los horarios se guardan localmente para sobrevivir al cierre de la aplicación.
- El clima exterior se consulta con Open-Meteo y geolocalización del navegador.
- El microclima del nido se calcula por separado y cambia con las herramientas.
- Si la consulta meteorológica falla, se conserva la última lectura válida; no se inventa una condición meteorológica nueva.

## Publicación gratuita
En GitHub: Settings → Pages → Deploy from a branch → main → /(root) → Save.
La app se publica en GitHub Pages.

## Estado de esta primera versión
Prototipo funcional inicial: selección visual de 20 huevos, incubación de 72 horas, microclima, herramientas, lectura meteorológica local y persistencia en el navegador.

## Próximas mejoras
- Arte original definitivo para huevos y criaturas (la especie no se muestra antes de nacer).
- Catálogo secreto de criaturas con rasgos y evoluciones.
- Balance fino de tolerancias por huevo, peligros ambientales graduales y pruebas de continuidad.
- Persistencia de nacimiento y resultado tras reinicios; sincronización horaria más robusta.
