mGLO task - browser version
===========================

Nothing to install. You need Google Chrome and working sound (headphones are best).
This is the same task as the Python version (../mGLO-PyBrowser), except that it has no Python program
behind it, so the data file is downloaded at the end instead of being saved and uploaded.

1. Open index.html in Chrome (double-click it, or right-click > Open With > Google Chrome),
   or open the web address where it is hosted. Keep index.html and stimuli.js together.

2. Type your participant ID (e.g. P01) and click Start. The task goes full screen.

3. Sound check: you hear a bark and a meow (P plays them again). Press SPACE when you hear them clearly.

4. Each block starts with a "New block" page that plays the block's correct sequence (R plays it again).
   Press SPACE to begin the block. Keep your eyes on the dot. After the third item:
   F = same as the normal correct sequence,  J = the picture, the sound, or both were different or missing.
   Your choice lights up blue and the dot turns green (correct) or red (wrong). ESC stops at any time.

5. At the end, the data file is downloaded to the Downloads folder, named like
   mGLO_task_P01_20261204_101500.csv. Please send it to the experimenter.

Everyone does the full session: six blocks, each once, in a new random order (664 trials, about 40 minutes).
For testing only, add to the address: ?scale=0.1 (fewer trials) and/or &blocks=1+3 (only these blocks).

Data columns: participant, block_order, block, block_name, trial, habituation, condition, sequence,
standard, response (same / different), rt_ms_from_stim3, correct, focus_lost.
Stimulus credits: stimuli/CREDITS.txt.
