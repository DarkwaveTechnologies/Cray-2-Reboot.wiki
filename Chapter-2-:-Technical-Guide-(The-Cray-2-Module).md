# THE CRAY-2 MODULE

## General Description
The CRAY-2 module is made up of eight printed circuit boards. The boards are stacked one on top of another. An assembled module is four inches wide, eight inches long, and one inch deep.

## Assembled Module Layout 
Each board of the eight board module is labeled using three sequential letters of the alphabet.


## Fields of a CRAY-2 Module Printed Circuit Board
Each board of an eight board module is divided into fields. The majority of the area of a board is allocated for three fields of gate array chips. A single letter defines each chip field. This letter corresponds to the letter that was used to define the board of the module. These chip fields contain gate array chips, termination resistors and interboard jumper pins. A second type of field, labeled the Y field, is located on the power bue end of each board. The Y field is used exclusively for interboard jumper pins. The third field is located on the connector end of each board. This field is labeled the Z field. The Z field is where the contector is attached.
 




MODULE MAPS
The module maps are a layout of a module. Each board on a module is divided into three fields. The first board in the module is the ABC board where A, B, and C are the fields, and the last board is VWX. Each field is divided into four columns and eight rows of chip locations. A 3-character designator heads each location. The first character is the field or board identifier, the second character is the location in the field, and the third character is the chip type that is used.
Underneath each designator are spaces for four Boolean terms. Each of those terms is an output. If only one term appears in the location the chip has or is using only one output. The terms are read from left to right, top to bottom. The first term listed corresponds to the first set of outputs off of the chip. If a Chip has more than four sets of outputs, and more than four are used, only the first four are listed.
 




BOOLEAN RECONSTRUCTION
The Boolean reconstruction contains all the Boolean equations for a module. The equations are alpabetized according to the Boolean term that is the output signal. The Boolean reconstruction contains two columns. The first column is the map location and chip type of the output signal of the equation; column two is the equation. In the equations uppercase terms are true outputs and lowercase terms are inverted outputs. Three asterisks mean a forced one, and three dashes (-) mean a forced zero.

Examples:

