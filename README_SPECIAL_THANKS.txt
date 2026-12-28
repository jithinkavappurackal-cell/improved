BIRTHDAY WEBSITE — UPDATED SETUP
================================

MAIN FILES
- index.html
- style.css
- script.js

Keep all three files together in the same folder.

IMPORTANT: The ZIP you supplied did not contain the original img/ or music/ folders.
Keep your existing img/ and music/ folders beside these files so your photos and
background song continue to load. The website now shows a friendly placeholder if a
photo file is missing instead of leaving a broken image icon.

PHOTO AND MUSIC FILES
---------------------
Your existing photo paths are configured in CONFIG.photos near the top of script.js.
Do not rename or move those files unless you also update the paths in CONFIG.photos.

The Special Thanks page currently uses these exact paths in index.html:
- img/thanks1.jpeg
- img/thanks2.jpeg
- img/thanks3.jpeg

The background music path is configured as:
- music/Aaraadhike.mp3.mpeg

If your files use different names or extensions, update the relevant paths.

NEW FEATURES
------------
1. Our Memory Book: a scrapbook gallery made from the photos in CONFIG.photos.
   Select a photo to open it in the full-screen viewer.
2. Guess the Memory: a small photo-based guessing interaction. Select an option to
   reveal the memory note, then press Next memory.
3. Full-screen photo viewer: click a Polaroid, Memory Book photo or final slideshow
   photo. Use the arrows or keyboard arrow keys to move; press Escape to close.
4. Our Journey Together: a timeline after the 10 Reasons page.
5. Open When letters: select an envelope to reveal its message.
6. Your Reply: appears after Special Thanks. The visitor can select a response and/or
   write a message. The reply appears on the page and is saved in this browser using
   localStorage. It is not sent to another device or email.

CUSTOMIZE THE MEMORY BOOK AND QUIZ
----------------------------------
Open script.js and find CONFIG near the top.
- memoryCaptions: change the captions shown below Memory Book photos.
- memoryQuiz: change each photo index, question, options and reveal message.
  The photo index starts at 0 (0 means the first photo in CONFIG.photos).
  The default quiz answers are playful prompts, not right-or-wrong answers.
  Replace the sample reveal notes with the real stories behind your photos.

OTHER CUSTOMIZATION
-------------------
- Edit the timeline dates, headings and descriptions in the section id="s-journey"
  in index.html.
- Edit the four Open When messages in the data-letter attributes in index.html.
- Edit the reply choices in the section id="s-reply".
- Edit the name, passcode, birthday date, music path, photos, letter and final wish
  in CONFIG near the top of script.js.

WEBSITE FLOW
------------
Password -> Birthday greeting -> Balloons -> Candle -> Wish -> Photo Polaroids
-> Our Memory Book -> Guess the Memory -> Our Little Universe -> 10 Reasons
-> Our Journey Together -> Open When letters -> Personal letter -> Grand Finale
-> Special Thanks -> Your Reply.

CHECKLIST BEFORE SHARING
------------------------
1. Keep your img/ and music/ folders beside index.html.
2. Confirm every path in CONFIG.photos exists in the img/ folder.
3. Confirm img/thanks1.jpeg, thanks2.jpeg and thanks3.jpeg exist, or edit their paths.
4. Confirm music/Aaraadhike.mp3.mpeg exists, or update CONFIG.musicPath.
5. Personalize the sample Memory Book captions and quiz reveal notes.
6. Open index.html in a browser and click through every page before sharing.
