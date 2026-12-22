EUCLIDEAN DISTANCE TO THE NEAREST HOSPITAL - widget readme
V1, Dec. 2026

PURPOSE
Teaches how a raster of distances to the nearest hospital is built, then how
thresholding turns it into a low-accessibility raster (0 / 1).
One self-contained file: euclidean_distance_widget.html (no dependencies).
Embed in Moodle with an iframe pointing to the GitHub Pages URL.

THE FOUR STEPS (explanation text: STEPS array in the script)
1. Grid         cell size slider.
2. Hospitals    click the map to place up to 5 hospitals; drag to move.
                Each hospital point becomes a source cell (blue).
3. Distances    Play / Step / Fill all / Clear compute the raster cell by cell
                (row by row). Click a cell or use arrow keys to see dx, dy and
                the distance to every hospital; the nearest is highlighted.
4. Low access   threshold slider. Cell = 1 (grey) if distance > threshold,
                0 (light green) otherwise. The threshold is marked on the colour bar.

CALCULATION
d = cell size * sqrt(dx^2 + dy^2), with dx, dy = differences in columns / rows
between the cell and a source cell (centre to centre).
Cell value = minimum d over all source cells.
Binary value = 1 if value > threshold, else 0.

FILE STRUCTURE (labelled sections inside the file)
1. CSS          colours are variables in :root (change them to match SIAP)
2. HTML         step bar, explanation box, map column, control cards
3. JAVASCRIPT   3.1 CONFIG  3.2 STATE  3.3 MATHS  3.4 DRAWING  3.5 PANEL  3.6 EVENTS

PARAMETERS (CONFIG object, section 3.1)
areaW, areaH        study area size in km (60 x 40)
cellSizes           slider values in km, coarse to fine; must divide areaW and areaH
defaultSizeIndex    starting position in cellSizes (2 = 5 km)
dmax                distance (km) at the end of the colour ramp (40)
maxHospitals        5
exampleHospitals    positions used by the "Use example" button (km, origin top-left)
ramp                colour stops of the distance ramp (currently the original green to red).
                    Colour-blind-friendly alternative: [0,'#fde725'], [0.25,'#5ec962'],
                    [0.5,'#21918c'], [0.75,'#3b528b'], [1,'#440154']
thresholdDefault    5 km;  thresholdMin / thresholdMax = slider range
playSpeed           cells per second for Play (3)
goodColour/lowColour  colours of 0 and 1 in the binary raster
(Keep goodColour and lowColour equal to --good and --low in the CSS.)

MAIN ELEMENTS (ids)
stepper, exTitle, exText, btnBack, btnNext   step bar and explanation
map (canvas), legendBar, thMarker            map and colour bar with threshold marker
sizeSlider, showValues                       grid card
btnExample, btnRemove, btnClearH, hospStatus hospitals card (step 2)
btnPlay, btnStep, btnFill, btnClear, status  compute card (step 3)
detail                                       selected cell card (steps 3 and 4)
thBox, thSlider, thOut, thStats              threshold box (step 4)
Elements with data-steps="3 4" are shown only in those steps.

MAIN FUNCTIONS
setGrid / refreshSources   build the grid, convert hospitals to source cells,
                           recompute the minimum distance of every cell
distancesFor(r, c)         dx, dy, d for one cell and every hospital
binaryOf(v)                thresholding
draw / drawCalculation     canvas drawing, nearest line and dx / dy triangle
goStep                     moves between steps and resets what must be reset

LIMITS
Straight-line distance only (no roads or rivers). Cell sizes are chosen so the
grid divides the area exactly. If several hospitals fall in one cell they share
one source cell.
