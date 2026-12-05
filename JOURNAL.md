# mood-bot build journal
## Dec 4, 2026: setting up and figuring out where to start (1 hr)
Finally decided on building a desk mood tracker robot after zoning out around a bunch of astronomy ideas. Made repo today (and accidentally clicked into GitHub codespaces first before figuring out how to add files).
Right now the plan is to use an ESP32, a small OLED screen for pixel faces, a few buttons to log moods, some LEDs, and one micro servo so its head can nod. I haven't touched PCB software before, so next I am opening EasyEDA to figure out how schematics usually work.



## December 4, 2026 — Hit 0 DRC errors & exported the Gerber zip (~6 hours)

I spent around six hours on the Mood Tracker Robot PCB today, mostly untangling the last couple of `GND` connection errors and `0mil` clearance overlaps squeezed between `U2` and `CN1`. Tight spacing kept pinching off the ground pour, and `Alt+W` kept triggering browser shortcuts, so I stripped out the crowded tracks, manually routed the isolated ground pins, and rebuilt the copper pour (`Shift+B`).
<img width="1221" height="814" alt="Screenshot 2026-12-05 143638" src="https://github.com/user-attachments/assets/592e469e-cd62-4350-a4a8-a6c2ca9c9c85" />

<img width="1522" height="825" alt="Screenshot 2026-12-05 144826" src="https://github.com/user-attachments/assets/a184b4bf-66ec-4bd3-a2f3-6b646930c292" />


I finally got **DRC Check Complete - No issues found**, saved the board (`Ctrl+S`), and exported `Gerber_PCB1_2026-12-04.zip` via One Key Export for the 2-layer board (~62.55mm x 58.24mm).
<img width="1512" height="807" alt="Screenshot 2026-12-05 144624" src="https://github.com/user-attachments/assets/bed86d44-7684-458f-85b0-db778e4e2090" />


### Done Today
* I fixed `0mil` clearance overlaps between `OLED_SCL` and `GND` near `CN1` and `U2`
* I connected the last isolated `GND` pads (`U2` and `CN1`) and rebuilt the copper pour (`Shift+B`)
* I verified 0 DRC errors and exported `Gerber_PCB1_2026-12-04.zip`
<img width="1914" height="872" alt="drcverified" src="https://github.com/user-attachments/assets/d9cc5bce-a632-4de3-ac18-23e73c792d00" />
