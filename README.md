# KESTREL: Solace Bay

An original open-world superhero flight game in one file. Open `index.html` in a recent browser. Nothing is downloaded, so it also works offline.

## Play

| Action | Desktop | Phone |
| --- | --- | --- |
| Move | W A S D | Left joystick |
| Look and aim | Mouse | Drag the right side |
| Take off, climb | Space | FLY |
| Boost | Shift | BOOST |
| Descend | Ctrl or C | DESCEND |
| Hover hold | H | HOVER |
| Land | L | LAND |
| Pulse lances | Left click | PULSE |
| Missiles | Right click | MISSILES |
| Lock on | E | LOCK ON |
| Melee | F | MELEE |
| Nova Burst | R | NOVA |
| Pause | Esc | Pause button |

Ctrl+W closes a browser tab. Use C to descend while flying forward, or play full screen.

## Install it

On the [live page](https://claudejatin1.github.io/iron-man/), choose **Install app** or **Add to Home screen** in the browser menu. On an iPhone use Share, then *Add to Home Screen*. The game gets its own icon, opens full screen and works offline.

`manifest.webmanifest`, `icons/` and `sw.js` make this work. `sw.js` fetches new files whenever there is a connection, so it needs no change when the game is updated.

## Edit

The file is ordered as styles, HTML, then the game script in 16 numbered sections. The three.js library (r188, MIT licence) is one long minified line at the end.
