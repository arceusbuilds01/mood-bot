# mood-bot build journal
## Dec 4, 2026: setting up and figuring out where to start (1 hr)
Finally decided on building a desk mood tracker robot after zoning out around a bunch of astronomy ideas. Made repo today (and accidentally clicked into GitHub codespaces first before figuring out how to add files).
Right now the plan is to use an ESP32, a small OLED screen for pixel faces, a few buttons to log moods, some LEDs, and one micro servo so its head can nod. I haven't touched PCB software before, so next I am opening EasyEDA to figure out how schematics usually work.



## December 4, 2026 — Hit 0 DRC errors & exported the Gerber zip (~6 hrs)

I spent around six hours on the Mood Tracker Robot PCB today(ik this should not take as much time but this is my first project after all), mostly untangling the last couple of `GND` connection errors and `0mil` clearance overlaps squeezed between `U2` and `CN1`. Tight spacing kept pinching off the ground pour, and `Alt+W` kept triggering browser shortcuts, so I stripped out the crowded tracks, manually routed the isolated ground pins, and rebuilt the copper pour (`Shift+B`).
<img width="1221" height="814" alt="Screenshot 2026-12-05 143638" src="https://github.com/user-attachments/assets/592e469e-cd62-4350-a4a8-a6c2ca9c9c85" />

<img width="1522" height="825" alt="Screenshot 2026-12-05 144826" src="https://github.com/user-attachments/assets/a184b4bf-66ec-4bd3-a2f3-6b646930c292" />


I finally got **DRC Check Complete - No issues found**, saved the board (`Ctrl+S`), and exported `Gerber_PCB1_2026-12-04.zip` via One Key Export for the 2 layer board (~62.55mm x 58.24mm).
<img width="1512" height="807" alt="Screenshot 2026-12-05 144624" src="https://github.com/user-attachments/assets/bed86d44-7684-458f-85b0-db778e4e2090" />


### Done Today
* I fixed `0mil` clearance overlaps between `OLED_SCL` and `GND` near `CN1` and `U2`
* I connected the last isolated `GND` pads (`U2` and `CN1`) and rebuilt the copper pour (`Shift+B`)
* I verified 0 DRC errors and exported `Gerber_PCB1_2026-12-04.zip`
<img width="1914" height="872" alt="drcverified" src="https://github.com/user-attachments/assets/d9cc5bce-a632-4de3-ac18-23e73c792d00" />

## December 5, 2026: made the BOM (6 hrs)

Worked on the bom and repo setup for moodbot today. went through parts for the ESP32-C3 supermini, oled screen, sg90 servo, ws2812b leds, 0805 caps, 6x6mm smd buttons, headers, dupont wires, USB C data cable, and a cheap 60w soldering kit.

checked which stuff makes sense from lcsc vs Daraz nepal and added a rough shipping line so the total isn't way off. swapped out bad search links for direct product links and fixed the button part to smd so it actually matches the board.

put the finished BOM.csv in the repo and started adding the bom table and file links into README.md. still need to double check the gerber zip, confirm how hack club handles daraz receipts in nepal, and start on the 3D enclosure and code tests once parts get sorted.

# Build Log: Moodbot Enclosure & Mechanical Sanity Check

## Date: December 6, 2026(7 hrs)

Today was supposed to be a chill CAD session. Instead, I spent half the afternoon arguing with physics and three tiny right angle switches (`SW-TH_4P-L7.5`) that decided to hide behind the enclosure wall like they are avoiding taxes.

### What Actually Happened
* **Touch & Gesture Reality Check:** Briefly considered making the robot react to hand waves and taps like a futuristic sci-fi companion, then remembered my PCB is already routed and exported. Future problem.
* **The Great Button Betrayal:** Realized my right angle switches sit recessed from the case wall with almost zero gap for plungers or levers. Briefly stared at the four plastic rivets on the switch face wondering if they were extra pins (spoiler: they are not, glad I checked before soldering anything to them).
* **The Wiring Pivot:** Gave up on fancy 3D printed mechanical levers and decided to wire all 3 switches off board with 6 leads total (2 per switch). Less CAD pain, slightly more soldering later.
* **Tilting Head Arc:** Started designing a tilting head to house the OLED screen using a micro servo (SG90) on one side and a pivot pin on the other. Also mapped out a slack loop for the 4 OLED wires across the hinge axis so the robot does not decapitate its own display every time it nods.
<img width="1903" height="919" alt="image" src="https://github.com/user-attachments/assets/bed7c475-1cd0-4be8-80b0-551942b86fd5" />

### Current Status
* Buttons: Solved via off board wires.
* Head: Tilting mechanism planned out in Onshape, Section View is keeping me honest.
* Mental state: Ready to print something before I change my mind again.(watched a lot of tutorials on youtube but I am still clueless.):(

# dev log: moodbot :)

## date: December 8, 2026 (2 hrs)

Today I finally figured out how to make the head tilt. I have been dwelling on this single mechanical problem like my life depends on it, and after a few failed attempts and questionable CAD choices, the neck joint actually makes sense now :)
Tbh I can't even figure out how to conncet servo with head and neck, it literally drove me crazy.

### what happened today
* **the tilt mechanism:** figured out how to mount the SG90 micro servo horizontally inside the neck so the head can nod properly.
* **head dimensions:** planned out the head and pivot measurements so everything fits together nicely and stays proportional.(dont want any issues later btw)
* **scrapped ideas:** failed a couple of earlier mount designs before landing on a setup that actually works in real life. Im not totally sure about it tho.

### note
I am still a beginner at 3D CAD and hardware enclosures, so my apologies :) learning as I go.
this CAD thing is frying me but Im having fun too.

## December 10, 2026 - Finished the robot head and wrapped up CAD (2.5hrs)

Finally got the rest of the CAD done so I never have to fight Onshape's Shell tool again. 

Spent the last two hours fighting for my life trying to hollow out this 64x30*64mm robot head without Onshape throwing a tantrum and exploding the neck joint. Had to physically yank the head block away from the body using Transform just so the software would stop trying to shell the entire robot into a paper bag andd here we go again!! It was not letting me transform the head at all so I made the head again in another part, cut out the 25x14mm window for the 0.96" OLED screen (shifted down a bit so the top header pins actually fit instead of snapping off), and then I added fillet in all corners. I also added two cute ahh ears in the top of the head to make it cuter.
<img width="1910" height="863" alt="Screenshot 2026-12-10 223104" src="https://github.com/user-attachments/assets/a635e9d2-5df8-4429-af41-7fd246860039" />
Honestly a miracle nothing is red in the feature tree rn. The body (69.55 x 65.24 x 60mm), USB-C cutout, switch holes, and head shell are all completely done.
<img width="1900" height="861" alt="Screenshot 2026-12-10 223211" src="https://github.com/user-attachments/assets/f158ded0-ac73-45b3-86f4-57bc6aeda89e" />

### What's left
- Export the STLs and 3D print everything
- Actually assemble the physical parts and pray my tolerances don't require a Dremel
- Write the codes.
