FS1Canvas - rotation test faces
================================
Each file shows ONLY the Minutes readout, in yellow, in the middle of the screen. Nothing else is shown.

How to run one:  Faces tab > "Open .bin" > pick the file > Send.
Afterwards send any normal face to put the watch back (a face from the Faces tab is fine).

test-A-tens-only.bin   (cells 130 px wide, first digit on screen, second cell pushed past the right edge)
  Expected if the watch clips off-screen drawing:  ONE yellow digit, the TENS digit of the minutes,
  right of centre.  e.g. at 10:47 you see a single 4.

test-B-units-only.bin  (same, but the widget starts at x = -130, i.e. left of the screen)
  Expected if the watch accepts negative positions:  ONE yellow digit, the UNITS digit of the minutes,
  left of centre.  e.g. at 10:47 you see a single 7.

Please note, for each test:  how many digits you see, where, and whether anything else looks wrong
(garbage pixels, a digit wrapped onto another row, the screen blanking, a failed send).
