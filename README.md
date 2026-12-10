# Enviar partidas a un estudio de Lichess

Página puente de la app de partidas de ajedrez. Recibe en el enlace el nombre del torneo y sus partidas (PGN).
Entra en Lichess con tu cuenta (OAuth con PKCE, permisos `study:read` y `study:write`), busca o crea el estudio con el
nombre del torneo e importa solo las partidas que todavía no están en él.

Es una página estática publicada con GitHub Pages:
- no hay servidor;
- el acceso a Lichess se guarda solo en tu navegador, y lo puedes retirar en Lichess → Preferencias → Seguridad;
- este repositorio no contiene partidas ni claves.

El código original está en el repositorio `ajedrez-pgn` (`puente/index.html`).
