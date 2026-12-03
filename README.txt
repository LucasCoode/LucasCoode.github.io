mGLO task - browser version
===========================

Nothing to install. You need Google Chrome and working sound.

1. Open the mGLO-Browser folder and open index.html in Chrome:
   - double-click index.html, or
   - if it opens in another browser: right-click index.html > Open With > Google Chrome.
   Keep index.html, stimuli.js and the stimuli folder together.

2. On the start page, type the participant ID (e.g. P01), choose "Full session" (about 41 min) or
   "Short demo" (about 8 min), and click Start. The task goes full screen.

3. Each block starts with an instruction screen; press SPACE to begin it.
   Keep your eyes on the dot. Three items appear (dog or cat picture and/or bark or meow).
   After the third item:  F = same as the normal sequence,  J = different or missing.
   The dot turns green (correct) or red (wrong).
   ESC stops the session at any time; the data recorded so far are kept.

4. At the end, the data file is downloaded automatically to the Downloads folder,
   named like mGLO_task_P01_20261203_171500.csv. If it is missing, click "Download data again".
   If the page was closed by accident, open index.html again: the start page offers
   "Download the previous session's data".

Blocks (optional field on the start page; empty = all six in random order):
   1 Dog + bark     3 Dog picture only     5 Bark only
   2 Cat + meow     4 Cat picture only     6 Meow only

Data columns: participant, block_order, block, block_name, trial, habituation, condition, sequence,
standard, response (same / different / none), rt_ms_from_stim3, correct.
Same design and data format as the Python version in ../mGLO-PyGame.
