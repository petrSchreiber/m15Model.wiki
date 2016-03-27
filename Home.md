m15 model project is an effort to bring more user friendly model handling to thinBasic.

## How to start using it
Download the latest version of unit from [Releases](https://github.com/petrSchreiber/m15Model/releases/)

Since then, you should be able to reference it easily as:

    #include "m15Model.tbasicu"

## Examples of usage
There are many units in the project, but most of the time, you will need to work just with the m15Model.

    dim model as m15Model

You can load the data from file:

    model.FromFile("C:\myModel.m15")

... or from memory:

    String memoryBuffer = file_load("C:\myModel.m15")
    model.FromMemory(memoryBuffer)

To draw the model later, it is as simple as calling:

    model.render

##Where to get support
Please join us at the heart of ThinBASIC - at official forums. There is dedicated [discussion](http://www.thinbasic.com/community/showthread.php?12666-M15-reimplementation-via-GBuffers)