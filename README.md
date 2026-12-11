# Spaceman para mis amigos

Laboratorio y simulador del juego tipo *crash* **Spaceman**. Todo funciona con créditos ficticios, sin dinero real.

## Contenido

| Archivo | Qué es |
|---|---|
| `spaceman.html` | Juego completo en un solo archivo (HTML + JS, sin dependencias). Ábrelo en cualquier navegador. |
| `simulador2.py` | App de Streamlit con análisis de Markov, simulador PRNG y el juego incrustado en la pestaña «🎮 Jugar Spaceman». |

## Cómo usarlo

**Solo el juego:** abre `spaceman.html` con doble clic, o súbelo a GitHub Pages o Netlify para compartirlo con tus amigos.

**Con Streamlit:**

```bash
pip install -r requierements.txt
streamlit run simulador2.py
```

## Mecánicas incluidas

- Ronda en tres fases: 7 s de apuestas, vuelo con el multiplicador subiendo desde x1.00, y choque.
- Dos apuestas por ronda (A y B), de 0.10 a 100 créditos.
- Retirar, Retirar 50% (cobras la mitad y la otra mitad sigue volando), Auto retiro, Auto 50% y Auto apuesta por N rondas.
- Las apuestas hechas durante el vuelo pasan a la siguiente ronda.
- Ganancia máxima x5000, con cobro automático de las apuestas activas.
- RTP 96.5%: `P(choque ≥ m) = 0.965 / m`, con números de `crypto.getRandomValues`.
- Historial de multiplicadores, jugadores simulados en vivo, historial de tus apuestas y estadísticas de sesión.
- La pestaña «Estadísticas» genera la secuencia de estados 1/2/3 que usa el análisis de Markov de `simulador2.py`.

El saldo y las estadísticas se guardan en el navegador (`localStorage`).
