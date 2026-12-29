<p align="center">
  <img src="docs/readme/banner.svg" width="100%" alt="MCV Frontend Internship, by Mina. Six pages and ten JavaScript exercises.">
</p>

My frontend internship work at MCV: a profile card, a sticky note board, a CSS animation, a logo, a Bootstrap landing page and a set of JavaScript exercises.

**The banner is built from the work itself.** The frame comes from the logo task, the green underline from PhotoFolio, the note from the sticky board, and its messages from the fortune button. The shapes run the keyframes from [`animation.css`](animation.css).

**[Gallery](#gallery)** · **[JavaScript exercises](#javascript-exercises)** · **[Run it](#run-it)** · **[What I practiced](#what-i-practiced)**

## Gallery

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="photofolio-bootstrap/photofolio.html"><img src="docs/readme/photofolio.png" width="100%" alt="PhotoFolio landing page with a dark hero section and a photo gallery"></a>
      <h3>PhotoFolio</h3>
      <p>A photographer's landing page with a collapsing navbar, a hero and an eight-photo grid with hover overlays.</p>
      <p><b>Bootstrap 5, CSS</b><br><a href="photofolio-bootstrap/photofolio.html">HTML</a> · <a href="photofolio-bootstrap/photofolio.css">CSS</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="index.html"><img src="docs/readme/profile-card.png" width="100%" alt="Profile card with a photo, name, role and skill tags"></a>
      <h3>Profile card</h3>
      <p>Centered with CSS Grid. The photo is cropped with <code>object-fit</code>, and the skill tags wrap with Flexbox.</p>
      <p><b>HTML, CSS</b><br><a href="index.html">HTML</a> · <a href="index.css">CSS</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="animation.html"><img src="docs/readme/animation.svg" width="100%" alt="A pulsing circle, a square travelling in a square path and a rotating triangle"></a>
      <h3>Shapes in motion</h3>
      <p>A circle pulses, a square travels a square path, and a triangle spins as it grows. There is no JavaScript.</p>
      <p><b>CSS keyframes</b><br><a href="animation.html">HTML</a> · <a href="animation.css">CSS</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="StickyNote.html"><img src="docs/readme/sticky-notes.png" width="100%" alt="Sticky note board with three yellow notes and a red Help button"></a>
      <h3>Sticky notes</h3>
      <p>One page, three kinds of positioning: a sticky header, absolutely placed notes and a fixed Help button.</p>
      <p><b>CSS positioning</b><br><a href="StickyNote.html">HTML</a> · <a href="StickyNote.css">CSS</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="logo.html"><img src="docs/readme/logo.png" width="100%" alt="Mina logo inside a rounded white frame with gaps near one corner"></a>
      <h3>Logo</h3>
      <p>A text logo with no image files. The frame and the gaps in it are drawn with <code>::before</code> and <code>::after</code>.</p>
      <p><b>CSS pseudo-elements</b><br><a href="logo.html">HTML</a> · <a href="logo.css">CSS</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="JavaScript%20Tasks/exam.html"><img src="docs/readme/fortune-button.png" width="100%" alt="Magic Fortune Button page showing the fortune: You will dream in JavaScript tonight"></a>
      <h3>Magic Fortune Button</h3>
      <p>Each click picks a random fortune from an array and writes it to the page.</p>
      <p><b>JavaScript, DOM</b><br><a href="JavaScript%20Tasks/exam.html">HTML and JavaScript</a></p>
    </td>
  </tr>
</table>

### Pick a fortune

Choose a card, then click to open it.

<details><summary>🔮 First card</summary><br><blockquote>A bug-free day is coming your way.</blockquote></details>
<details><summary>🔮 Second card</summary><br><blockquote>You will find the semicolon you've been looking for.</blockquote></details>
<details><summary>🔮 Third card</summary><br><blockquote>A cup of coffee will solve your programming bug.</blockquote></details>

## JavaScript exercises

All ten are in [`exam.js`](JavaScript%20Tasks/exam.js). Each link opens the solution at its line.

| # | Exercise | Input | Output |
|--:|---|---|---|
| 1 | [Swap two variables without a third](JavaScript%20Tasks/exam.js#L1) | `a = 5, b = 10` | `a = 10, b = 5` |
| 2 | [Find the largest number](JavaScript%20Tasks/exam.js#L10) | `[4, 9, 2, 7, 5]` | `9` |
| 3 | [Count the vowels](JavaScript%20Tasks/exam.js#L22) | `"JavaScript is awesome"` | `8` |
| 4 | [Check for a prime](JavaScript%20Tasks/exam.js#L35) | `17` | `true` |
| 5 | [Reverse a string](JavaScript%20Tasks/exam.js#L46) | `"hello"` | `olleh` |
| 6 | [Sum the even numbers](JavaScript%20Tasks/exam.js#L53) | `[1, 2, 3, 4, 5, 6]` | `12` |
| 7 | [Remove duplicates](JavaScript%20Tasks/exam.js#L65) | `[1, 2, 3, 2, 4, 1, 5]` | `[1, 2, 3, 4, 5]` |
| 8 | [FizzBuzz](JavaScript%20Tasks/exam.js#L77) | `1` to `30` | `1, 2, Fizz, 4, Buzz, …` |
| 9 | [Factorial](JavaScript%20Tasks/exam.js#L91) | `5` | `120` |
| 10 | [Loop over an object](JavaScript%20Tasks/exam.js#L102) | `car` | `brand: Toyota`, `model: Corolla`, … |

## Run it

There is nothing to build. Clone the repository and start a local server from its root folder:

```bash
git clone https://github.com/mina297/MCV-Frontend.git
cd MCV-Frontend
python -m http.server 8000
```

Then open any page:

| Page | Address |
|---|---|
| Profile card | <http://localhost:8000/> |
| PhotoFolio | <http://localhost:8000/photofolio-bootstrap/photofolio.html> |
| Shapes in motion | <http://localhost:8000/animation.html> |
| Sticky notes | <http://localhost:8000/StickyNote.html> |
| Logo | <http://localhost:8000/logo.html> |
| Magic Fortune Button | <http://localhost:8000/JavaScript%20Tasks/exam.html> |

> [!NOTE]
> Use a server instead of double-clicking the files. The profile card and PhotoFolio load images from the site root, so their photos won't appear otherwise. PhotoFolio also needs an internet connection for Bootstrap.

To run the exercises, use Node.js:

```bash
node "JavaScript Tasks/exam.js"
```

## What I practiced

- **Layout:** Grid for centering, Flexbox for wrapping, and the Bootstrap grid for a gallery that goes from one to two to four columns
- **Positioning:** sticky, absolute and fixed elements on one page
- **Motion:** keyframes, transforms and hover transitions
- **CSS drawing:** triangles from borders and frames from pseudo-elements
- **JavaScript:** arrays, strings, loops, functions, objects and click events

## Author

**Mina Elkomos Samaan Zakaria**, Full Stack Developer · [@mina297](https://github.com/mina297)

<sub>PhotoFolio is a practice build based on the BootstrapMade design credited in its footer.</sub>
