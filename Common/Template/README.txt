Eave template
=============

The template is a finished texture with simple grey shapes. Open it, draw over
the shapes, save it as PNG. Nothing has to be moved or cut out.

EaveLine_Template.png   For Photoshop, Krita, GIMP and similar programs.
EaveLine_Template.svg   For Inkscape, Affinity, Illustrator and similar
                        programs. One layer for each piece.
EaveLine_Guide.png      Help picture of the same size: frame and name of each
                        piece, and the wall below it. Put it on a layer below
                        your drawing and hide it when you save.

The sheet is 2048 x 2048 px. 128 px are 1 tile. The frame of a piece is always
in full tiles, for example 1 x 2 or 2 x 2. The frames are on a grid of 64 px,
half a tile. Set the grid of your program to 64 px and everything snaps to the
right place.

The west side is not drawn. The game mirrors the east side.


Names of the pieces
-------------------
N, NE, E ...    The side of the building the roof slope faces.
E > S           Corner from the east side to the south side.
outer / inner   The corner points out of the building / into the building.
45 / 90         45 degrees are used for diagonal eaves.
straight        Straight piece.
wall end        End of a wall that is open on 3 sides.
single wall     A wall that is open on 4 sides.
open end        The line of eaves ends here.
base            Drawn below the eaves on the north side. Always half a piece.


Drawing
-------
1. Open the template and draw over the grey shapes. Do not move the pieces, the
   game reads them from fixed positions.
2. Where a roof continues on the next tile, draw up to 8 px over the frame. The
   grey shapes already do this with 3 px, so that no gap is visible.
3. Use grey tones. The game multiplies them with the color of the material.
   In the template the south side is the brightest and the north side the
   darkest.
4. Save the whole sheet as PNG with a transparent background, 2048 x 2048 px.

The SVG has a hidden layer GUIDE with the same content as the help picture.
Switch it on if you need it and off again before you export. In Inkscape 1.2 or
newer every piece also has its own page. Export the first page, it is the whole
sheet.


Adding it to your mod
---------------------
Save the PNG as Textures/Things/Building/MyMod/MyEaves.png and an icon as
Textures/Things/Building/MyMod/MyEaves_Icon.png. Add this Def:

<Defs>
  <ThingDef ParentName="BaseEaveLine">
    <defName>MyMod_MyEaves</defName>
    <label>my eaves</label>
    <description>My own eaves.</description>
    <graphicData>
      <texPath>Things/Building/MyMod/MyEaves</texPath>
    </graphicData>
    <uiIconPath>Things/Building/MyMod/MyEaves_Icon</uiIconPath>
    <statBases>
      <MaxHitPoints>300</MaxHitPoints>
      <WorkToBuild>135</WorkToBuild>
      <Flammability>1.0</Flammability>
      <Beauty>1</Beauty>
      <Mass>1.5</Mass>
    </statBases>
    <costStuffCount>5</costStuffCount>
    <stuffCategories>
      <li>Woody</li>
      <li>Stony</li>
    </stuffCategories>
  </ThingDef>
</Defs>

Your mod has to load after Architecture of the Rim. Add EEG.Architecture to
modDependencies and loadAfter in your About.xml.

The eaves are then listed in the build menu. Straight pieces, corners and
diagonals are chosen automatically.


Roof view (optional)
--------------------
The roof view needs a pattern: RoofPatterns/MyEaves.png in your mod folder,
64 x 384 px, same file name as the texture. It has 8 blocks of 64 x 48 px from
top to bottom: N, NE, E, SE, S, SW, W, NW. Use a file from the Common/RoofPatterns
folder of this mod as a start. Without a pattern no roof is drawn.
