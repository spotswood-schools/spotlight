Spotswood Spotlight Fall 2026 - Flip Book

HOW TO PUT IT ON THE WEBSITE
1. Unzip this folder.
2. Upload the whole folder (index.html, page-flip.js, and the "pages" folder) to your web host, keeping the files together.
3. Link to index.html, for example: https://yoursite.org/spotlight/fall-2026/index.html

If your website platform only lets you paste embed code, host the folder somewhere that allows uploads and embed it with:
<iframe src="https://YOUR-LINK/index.html" style="width:100%;height:90vh;border:0" allowfullscreen title="Spotswood Spotlight Fall 2026"></iframe>

OPTIONAL: PDF DOWNLOAD BUTTON
Upload the PDF into the same folder, open index.html in a text editor, find
  const PDF_URL = "";
and type the PDF's file name between the quotes, e.g. const PDF_URL = "Fall_2026.pdf";

NOTES
- The "Text version" button shows the stories on the pages being viewed as plain, readable text (helpful for screen readers and ADA support).
- page-flip.js is the open-source StPageFlip library (MIT license, see page-flip-LICENSE.txt if included).
- Works on phones (one page at a time, swipe to turn) and computers (two-page spreads).
