# A Little World Made Just for Didi 💗

Everything is in `index.html`. No internet, installs or accounts needed.

## 1. Add your photos
1. Open the `images` folder.
2. Copy your 4–5 photos in and rename them exactly: `memory-1.jpg`, `memory-2.jpg`, `memory-3.jpg`, `memory-4.jpg`, `memory-5.jpg`.
   (Right-click > Rename on Windows. If Windows hides extensions, turn on View > Show > File name extensions. Use .jpg, or change the names in step 3.)
3. To change captions or filenames, open `index.html` in VS Code and edit the `PHOTOS` list near the top (look for "EASY SETTINGS").
4. Tip: shrink big phone photos to ~1200px wide so the site loads quickly.
Using only 4 photos? Delete the 5th line in `PHOTOS`. Missing photos show a cute placeholder.

## 2. Preview on Windows
- Easiest: double-click `index.html`.
- Or in VS Code: File > Open Folder, right-click `index.html`, "Open with Live Server" (install the free *Live Server* extension).
- Check on your phone too, ideally after deploying.

## 3. Deploy free with GitHub Pages
1. Create a free account at github.com.
2. Click **New repository**, name it e.g. `for-didi`. Choose **Private** only if your plan supports Pages on private repos; otherwise Public (anyone with the link can see it, so use a hard-to-guess name).
3. Click **uploading an existing file**, drag in `index.html` and the whole `images` folder (with photos), then **Commit changes**.
4. Go to **Settings > Pages**. Under Source choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. After 1–3 minutes your link appears: `https://YOUR-USERNAME.github.io/for-didi/`. Send it to Didi.

## 4. Final checklist
- [ ] "Open your little surprise" opens the envelope and scrolls to the letter
- [ ] Hug button shows hearts and a gentle message
- [ ] All 5 photos appear (or placeholders), and tapping one opens a larger view that closes
- [ ] Kitten feeling buttons change the face and caption
- [ ] "Okay, little brother" shows the hug kitten and message
- [ ] "I need a little time" shows the gentle message (button never moves)
- [ ] "Read my letter again" scrolls back up
- [ ] No sideways scrolling on your phone; text is readable
- [ ] Turn on "reduce motion" on your device: animations calm down

Privacy: no tracking, no external services, nothing is stored or sent. Her button choices are never saved.
