# 🚀 טייס החלליות · Spaceship Pilot

משחק חלליות לדפדפן שיאיר בנה עם Claude. עובד בטלפון, בטאבלט ובמחשב.

A browser space-shooter Yair built with Claude. Works on phones, tablets and computers.

## 🎮 לשחק · Play
https://galonce.github.io/spaceship-pilot/

## ⌨️ מקשים במחשב · Desktop keys
| מקש · Key | פעולה · Action |
|---|---|
| חצים / WASD · Arrows / WASD | לזוז · Move |
| רווח · Space | לירות (להחזיק = יריה טעונה) · Shoot (hold = charged shot) |
| Q | פצצה · Bomb |
| E | יכולת מיוחדת · Ability |
| X | להחליף נשק · Swap weapon |
| F | מגן מחזיר · Reflect shield |
| Shift | טורבו · Dash |
| R | חזרה בזמן · Rewind |
| C | צילום מסך · Screenshot |
| P | עצירה · Pause |

## 🛠️ טכני · Technical
- One `index.html`: canvas 2D, Web Audio music and sounds, no dependencies. `emoji.woff2` holds the pictures for devices without Apple emoji.
- Progress is saved in the browser (localStorage), separately on each site and device.
