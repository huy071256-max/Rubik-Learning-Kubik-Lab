================================================================================

KUBIK.LAB — 3x3 Rubik's Cube Learning Studio & Speedcubing Workbench

================================================================================



A self-contained 3x3 Rubik's Cube learning studio and practice workbench built

in a single index.html file (zero external dependencies, no build step).



Inspired by Dieter Rams industrial design and the practical layout of

speedcubing timers, KUBIK.LAB focuses on visualizing cube states, understanding

algorithm mechanics, and simulating the turning feel of popular speedcubes.



--------------------------------------------------------------------------------

FEATURES

--------------------------------------------------------------------------------

* Zero-Dependency 3D Engine: Runs directly on HTML5 <canvas> with exact layer

  permutations, direct facelet drag-to-turn, and damped orbit camera controls.

* Magnetic & MagLev Physics: Simulates magnetic snap/alignment feel and

  smoothness tuned to each hardware profile.

* X-Ray Magnetic Core Mode: Cutaway view to inspect the internal magnetic core.

* Piece Masking: Dim irrelevant pieces to focus strictly on Cross, X-Cross, F2L,

  OLL, or PLL recognition.

* Dynamic 2D SVG Diagrams: Algorithm diagrams computed directly from the live

  cube state rather than static images.

* Procedural Audio: Real-time mechanical turning sounds generated via the

  Web Audio API with live tuning sliders.

* 10 Scramble Modes: Dedicated scramble generators tailored to specific methods

  and solving stages.

* Stackmat-Style Timer: Hold Spacebar to arm/start/stop with Ao5, Ao12, and TPS

  tracking.

* 2-Sided Recognition Quiz: Drill fast case recognition directly in the UI.

* Searchable Algorithm Library: Quickly look up algorithms by method, stage, or

  case name.



--------------------------------------------------------------------------------

CURRICULUM & METHODS

--------------------------------------------------------------------------------

* CFOP: Cross, X-Cross, XX-Cross, Intuitive F2L, Advanced F2L, 2-Look OLL,

        Full OLL, Full 21 PLL

* Roux: FB (First Block), SB (Second Block), CMLL, LSE (Last Six Edges)

* ZB:   ZBLS, WV (Winter Variation), COLL, ZBLL

* ZZ:   EOLine

* LBL:  Layer by Layer (beginner fundamentals)



--------------------------------------------------------------------------------

10 HARDWARE-INSPIRED SKINS

--------------------------------------------------------------------------------

Each skin simulates a distinct look, magnet strength, and turning feel:

 1. GAN 16 MagLev MAX

 2. GAN 356 M

 3. MoYu WRM V11

 4. RS3M V5

 5. Tornado V4 Pioneer

 6. Tornado V4 Flagship

 7. Swift Block 355S

 8. DaYan GuHong Pro+ M

 9. Classic 1980s (non-magnetic)

10. Carbon Fiber Stealth



--------------------------------------------------------------------------------

QUICK START

--------------------------------------------------------------------------------

No installation or build tools required.



Option 1 - Open directly:

  Double-click index.html to open it in any modern browser supporting HTML5

  Canvas and the Web Audio API.



Option 2 - Run via local server:

  python3 -m http.server 8000

  Then open http://localhost:8000 in your browser.



--------------------------------------------------------------------------------

BASIC CONTROLS

--------------------------------------------------------------------------------

* Drag on a facelet   : Turn the corresponding layer

* Drag the background : Orbit the 3D camera

* Hold Spacebar       : Arm / start / stop the Stackmat-style timer



--------------------------------------------------------------------------------

NOTES

--------------------------------------------------------------------------------

* Brand and model names (GAN, MoYu, Tornado, Swift Block, DaYan, etc.) are used

  solely to simulate visual styles and turning characteristics for learning and

  practice purposes.

* You can edit index.html directly to add algorithms, tweak magnetic physics,

  or customize skins.



--------------------------------------------------------------------------------

LICENSE

--------------------------------------------------------------------------------

Optional: Add your preferred license (e.g., MIT License) when publishing.

================================================================================
