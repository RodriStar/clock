# 🕐 Rolex Clock

A minimal, animated analog clock built with vanilla HTML, CSS, and JavaScript. The clock updates in real time, showing the current hour, minute, and second with smoothly rotating hands.

![Rolex Clock Screenshot](img/screenshot.png)

---

## Features

- Real-time analog clock with no external libraries
- Smooth, continuously updating hour, minute, and second hands
- Clean circular design with a Rolex-style logo overlay
- Lightweight — no frameworks or dependencies

---

## Project Structure

```
rolex-clock/
├── index.html
├── style.css
├── index.js
└── img/
    └── rolex-logo-transparente.png
```

---

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/RodriStar/clock.git
   cd rolex-clock
   ```

2. **Open the app**

   Open `index.html` directly in your browser — no server or dependencies required.

---

## How It Works

- On load, `updateClock()` runs immediately so the hands show the correct time right away, then `setInterval` calls it every second.
- The current hour, minute, and second are read from a `Date` object.
- Each hand's rotation angle is calculated as a fraction of 360°, with the hour hand also factoring in the current minute for a smooth, gradual movement.
- The calculated angles are applied via CSS `transform: rotate()` on each hand.

```js
function updateClock() {
    const currentDate = new Date();
    const hour = currentDate.getHours() % 12;
    const minute = currentDate.getMinutes();
    const second = currentDate.getSeconds();

    const hourDeg = (hour / 12) * 360 + (minute / 60) * 30;
    hourEl.style.transform = `rotate(${hourDeg}deg)`;

    const minuteDeg = (minute / 60) * 360;
    minuteEl.style.transform = `rotate(${minuteDeg}deg)`;

    const secondDeg = (second / 60) * 360;
    secondEl.style.transform = `rotate(${secondDeg}deg)`;
}

updateClock();
setInterval(updateClock, 1000);
```

---

## Customization

| What | Where | How |
|------|-------|-----|
| Hand lengths | `style.css` | Edit the `height` values on `.hour`, `.minute`, `.second` |
| Hand/center colors | `style.css` | Change `background-color` on `.arrows div` and `.arrows::before` |
| Clock face background | `style.css` | Change `background-color` on `.clock` |
| Page background | `style.css` | Change `background-color` on `body` |
| Logo image | `index.html` / `img/` | Swap the `src` of the `<img>` tag with your own logo |
| Number labels | `index.html` | Edit the text inside `.twelve`, `.three`, `.six`, `.nine` |

---

## Built With

- HTML5
- CSS3
- Vanilla JavaScript

---

## Credits

This project was built by following a YouTube tutorial. The original source and structure were provided by the tutorial author — full credit goes to them for the design and logic approach.

**[HTML CSS JavaScript Projects | 20 HTML CSS JS Projects 2026](https://youtu.be/p5U77bZ0CEQ?t=15104)**

---

## License

This project is intended for educational and practice purposes.

Rodrigo Martínez I.
