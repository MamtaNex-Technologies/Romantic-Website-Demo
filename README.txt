ROMANTIC SURPRISE WEBSITE - DEMO
MamtaNex Technologies
================================

1. WHAT IS IN THE FOLDER
------------------------
index.html                        The whole website (HTML, CSS and JavaScript)
assets/images/photo1-6.jpg        Gallery pictures (portrait, 1200 x 1500)
assets/images/hero-bg.jpg         Introduction background
assets/images/rose.jpg            "Reasons" section background
assets/images/finale-bg.jpg       Final screen background
assets/images/heart.png           Glowing heart
assets/audio/romantic-music.mp3   Background music (loops)
assets/FONT-LICENSES.txt          Licences for the fonts built into index.html


2. HOW TO RUN
-------------
Extract the ZIP first. Do not open index.html from inside the ZIP.

Easiest way: double-click index.html. No internet or installation is needed.

Windows (PowerShell), if the ZIP is in Downloads:
    cd $HOME\Downloads
    Expand-Archive .\MamtaNex_Romantic_Website_Demo.zip -DestinationPath . -Force
    cd .\Romantic-Website-Demo
    Start-Process .\index.html

macOS (Terminal):
    cd ~/Downloads
    unzip -o MamtaNex_Romantic_Website_Demo.zip
    cd Romantic-Website-Demo
    open index.html

Linux:
    cd ~/Downloads
    unzip -o MamtaNex_Romantic_Website_Demo.zip
    cd Romantic-Website-Demo
    xdg-open index.html

Note: "unzip -o" and "-Force" overwrite an earlier extracted copy,
including any changes you made in it.


3. HOW TO VIEW IT ON A PHONE
----------------------------
Opening the file straight from a phone's file manager usually does not work
(pictures or animations may be missing). Serve it from your computer instead.

a) Connect the computer and the phone to the same Wi-Fi.
b) In a terminal, inside the Romantic-Website-Demo folder, run ONE of:
       py -m http.server 8000            (Windows, needs Python)
       python3 -m http.server 8000       (macOS / Linux, needs Python)
       npx serve -l 8000                 (any system, needs Node.js)
c) Find the computer's IP address:
       ipconfig                          (Windows: "IPv4 Address")
       ipconfig getifaddr en0            (macOS, Wi-Fi)
       hostname -I                       (Linux)
d) On the phone, open  http://YOUR-IP-ADDRESS:8000
   Example: http://192.168.1.5:8000
e) Press Ctrl + C in the terminal to stop.

If the phone cannot connect, allow the program through the computer's firewall
for private networks.
If music stays silent on an iPhone with the Python server, use "npx serve".
Run these servers only on a network you trust.

To send a link to a customer, upload the whole folder (keeping its structure)
to any static web host, for example your own hosting, Netlify or GitHub Pages.
Anyone who has the link can see the names, photos and letter, so get the
customer's permission before putting personal content online.


4. HOW TO CUSTOMISE
-------------------
Open index.html in a text editor (VS Code, Notepad++ ...) and search for
"PERSONALISE HERE". Everything below is inside the CONFIG object there.

  partnerName        Partner's name
  senderName         Who the surprise is from
  anniversaryDate    Write it like "14 February 2025" (drives the day counter)
  welcomeMessage     Small line above the welcome heading
  loveMessage        Line under the partner's name
  introQuote         Large quote in the introduction
  photos             List of picture paths
  photoCaptions      One caption per picture, same order
  backgrounds        Background and heart pictures
  musicFile          Path to the song
  playMusicOnOpen    true  = music starts when "Open Your Surprise" is tapped
                     false = music starts only from the "Play music" button
  memories           Timeline: date, title, text
  reasons            Cards: title, message
  letter             The love letter (keep the ` marks at the start and end)
  answers            Replies shown after the two "forever" buttons
  finalTitle         Final screen heading
  finalMessage       Final screen message
  footerText         Credit line at the bottom

Inside any text you can write {partnerName}, {senderName} or {anniversaryDate}.

Editing rules:
  - Keep the quotation marks and the commas.
  - To use a double quote inside a text, write \"
  - Save the file, then refresh the browser.

The memory dates in this demo are placeholders. Replace them for each customer.

Fixed headings and button labels ("Hey, Someone Special!", "Will You Stay With
Me Forever?" and so on) are ordinary text in the HTML above the script. Search
for the words to change them.

PHOTOS
  - Easiest: copy the customer's pictures over photo1.jpg ... photo6.jpg.
  - Portrait 4:5 fits exactly. Other shapes are cropped at the centre in the
    gallery and shown in full when tapped.
  - Resize to about 1200 x 1500 and keep each file under 300 KB.
  - 5 to 7 photos look best. To add one, add its path to "photos" and a line
    to "photoCaptions".
  - File names are case-sensitive on most web hosts (Photo1.JPG is not
    photo1.jpg). Convert iPhone HEIC pictures to JPG.

MUSIC
  - Replace assets/audio/romantic-music.mp3, or change "musicFile".
  - Use only music you have the right to use.
  - If the file is missing, the site still works and shows a short notice.

COLOURS
  - Edit the variables under "Design tokens" at the top of the <style> section.


5. CREDITS
----------
The pictures and the music were generated from scratch for this project. They
are illustrations, not photographs, and use no stock or third-party material.
Fonts: Cormorant Garamond, Great Vibes and Outfit, under the SIL Open Font
License 1.1 (see assets/FONT-LICENSES.txt). The embedded fonts cover Latin
text; other scripts, such as Devanagari, use the device's own font.


6. BROWSERS
-----------
Made for current versions of Chrome, Edge, Safari and Firefox. It has been
tested in Chrome at widths of 360, 390, 430, 768 and 1440 pixels (phone sizes
simulated). Check it on a real phone before showing it to a customer.
If the device is set to "reduce motion", animations are toned down.
