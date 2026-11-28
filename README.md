# Icy Tower – Edición IPET Nº 249 "Nicolás Copérnico"

| | |
|---|---|
| **Colegio** | IPET Nº 249 "Nicolás Copérnico" – Córdoba, Argentina |
| **Especialidad** | Informática |
| **Asignatura** | Laboratorio de Programación |
| **Curso** | 6° G |
| **Año** | 2026 |
| **Alumno/a** | [COMPLETAR: tobias olmos] |

🎮 **Jugar online (GitHub Pages):** [COMPLETAR:[https:
[(https://tobiequiolmos.github.io/tp-17-recuperatorio-de-informatica67/)](https://tobiequiolmos.github.io/tp-17-recuperatorio-de-informatica67/)
🎥 **Video de demostración:** [COMPLETAR:[ enlace de YouTube / Drive](https://youtu.be/cBYyI9CBzHI)]

## Créditos y proyecto base
Este trabajo es una adaptación del juego **Icy Tower** del repositorio
[chavi362/Icy-Tower](https://github.com/chavi362/Icy-Tower) (HTML, CSS y JavaScript).
Todo el código base pertenece a sus autores originales; este repositorio contiene
la personalización institucional y técnica pedida en el TP Recuperatorio de Laboratorio de Programación.

## Resumen de la adaptación

**Identidad visual (Etapa 2)**
- Paleta institucional: **bordó** `#7A1630`, **amarillo** `#F5C518`, **rojo** `#D32F2F` y **blanco**, aplicada en todas las páginas (títulos, botones, paneles, modales) y en el juego.
- **Escudo del IPET 249** visible en todas las pantallas (cartel inferior derecho) junto con el texto "Especialidad en Informática" (`css/institucional.css`).
- Fondo de página y pared del juego recoloreados a bordó.
- **Plataformas** nuevas con forma de *chip* de hardware (`first_block.png`, `second-block.png`, `third-block.png`): amarillo → rojo → blanco según el nivel de avance.
- **Personajes** con la remera bordó del colegio, el escudo real del IPET 249 en el pecho y anteojos (guiño a la informática).
- **Logos** de Icy Tower (`icyTower.png`, `icy-tower-start1.png`) con el escudo del colegio.

**Modificación de lógica en JavaScript (Etapa 3)** – archivo `js/tower.js`
- **Hitos temáticos de informática:** cada 3 puntos es un "piso". Al llegar a los pisos 5, 10, 15, 20 y 30 aparece un cartel en el canvas ("Piso 5: Variables", "Piso 10: Bucles for", "Piso 15: Funciones", "Piso 20: Redes y Hardware", "Piso 30: IPET 249 !!!").
- **Mensajes de Game Over** aleatorios con humor de programación ("Error 404: piso no encontrado", "Segmentation fault...").

| Qué hacía el código original | Qué hace con mi cambio |
|---|---|
| Solo cambiaba la imagen de las plataformas a los 25 y 50 puntos (`gameState.step`), sin avisarle al jugador. | Además, `checkMilestones()` compara el puntaje con la lista `milestones` y `drawBanner()` dibuja un cartel durante ~2,5 s. |
| Al perder mostraba siempre el mismo texto ("what do you want to do next?"). | Al perder se elige un mensaje al azar de `gameOverMessages` y se escribe en `#over-message`. |

Funciones agregadas: `checkMilestones()` (se llama dentro de `updateScore()`) y `drawBanner()` (se llama al final de cada frame en `mainLoop()`).

**Archivos modificados**
- `js/tower.js` (lógica), `html/tower.html` (id `over-message`).
- `css/*.css` (paleta) y `css/institucional.css` (nuevo: variables y escudo).
- `index.html` (nuevo, en la raíz): redirige a `html/home-page.html` para que GitHub Pages abra el juego directo.
- `html/*.html` (enlace a `institucional.css`, escudo, título).
- `html/icy-tower-home.html`: se eliminó `../JS_GAME/score.js`, una ruta que no existe en el repo (fallaba al publicar).
- `image/`: escudo, fondos, plataformas, personajes y logos.

## Controles
| Tecla / acción | Efecto |
|---|---|
| ← / → | Mover al personaje |
| ↑ | Saltar (mantener para saltar más alto) |
| Celular | Tocar para saltar, deslizar a los costados para moverse |

Cada bloque nuevo suma **3 puntos**. Hay que registrarse / iniciar sesión para jugar (los datos se guardan en el navegador).

## Cómo ejecutarlo en local
Abrir la carpeta con **Live Server** (VS Code) y entrar a `html/home-page.html`.
No abrir el HTML con doble clic: algunos recursos se bloquean sin servidor.

## Uso de IA
Ver [AI_LOG.md](AI_LOG.md).
