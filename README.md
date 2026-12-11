# Spaceman para mis amigos

Laboratorio y simuladores de los juegos **Spaceman** (tipo *crash*) y **Mines** (estilo Mines Dare2Win). Todo funciona con créditos ficticios, sin dinero real.

## Contenido

| Archivo | Qué es |
|---|---|
| `spaceman.html` | Juego completo en un solo archivo (HTML + JS, sin dependencias). Ábrelo en cualquier navegador. |
| `mines.html` | Juego de Mines en un solo archivo (HTML + JS, sin dependencias). |
| `simulador2.py` | App de Streamlit con análisis de Markov, simulador PRNG y los dos juegos incrustados en las pestañas «🎮 Jugar Spaceman» y «💎 Jugar Mines». |

## Cómo usarlo

**Solo los juegos:** abre `spaceman.html` o `mines.html` con doble clic, o súbelo a GitHub Pages o Netlify para compartirlo con tus amigos.

**Con Streamlit:**

```bash
pip install -r requierements.txt
streamlit run simulador2.py
```

## Mecánicas de Spaceman

- Ronda en tres fases: 7 s de apuestas, vuelo con el multiplicador subiendo desde x1.00, y choque.
- Dos apuestas por ronda (A y B), de 0.10 a 100 créditos.
- Retirar, Retirar 50% (cobras la mitad y la otra mitad sigue volando), Auto retiro, Auto 50% y Auto apuesta por N rondas.
- Las apuestas hechas durante el vuelo pasan a la siguiente ronda.
- Ganancia máxima x5000, con cobro automático de las apuestas activas.
- RTP 96.5%: `P(choque ≥ m) = 0.965 / m`, con números de `crypto.getRandomValues`.
- Historial de multiplicadores, jugadores simulados en vivo, historial de tus apuestas y estadísticas de sesión.
- La pestaña «Estadísticas» genera la secuencia de estados 1/2/3 que usa el análisis de Markov de `simulador2.py`.

## Mecánicas de Mines

- Tablero de 3×3, 5×5, 7×7 o 9×9 y número de minas configurable (de 1 hasta casillas − 1).
- Apuesta de 0.20 a 100. Las minas se colocan al azar al apostar y no cambian durante la ronda.
- Cada diamante sube el multiplicador y puedes cobrar después de cualquier casilla. Una mina hace perder la apuesta y revela el tablero.
- Multiplicador = `0.98 × C(N, k) / C(N − minas, k)` (RTP 98%), con ganancia máxima x10,000.
- Se cobra solo al destapar todos los diamantes o al llegar a x10,000.
- Botón «Elegir al azar», escalera de multiplicadores y probabilidad de acertar la siguiente casilla.
- Modo Auto: marcas casillas en el tablero y se juegan N rondas abriendo esas casillas.
- Pestañas de historial, tabla de pagos con probabilidades y estadísticas de sesión.
- Si recargas la página a mitad de ronda, la ronda se retoma tal como estaba.

El saldo y las estadísticas de cada juego se guardan en el navegador (`localStorage`).
