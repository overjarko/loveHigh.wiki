# Welcome to the loveHigh wiki(Love2d Module)!

This Modules goal is to offer a simple map with multiple octaves of Perlin noise. Adjustable octave count, decrease, starting pointfactor, resolution and size(must be 2^n and at least 2^starting pointfactor+octaves). Values of array range from 0-1.

## The function:
### Parameters:
Size: Size of the map(array)<br />
Octaves: Layers that get add onto each other resulting in the final map.<br />
Decrease: The higher the decrease the higher the smoothness(optional).<br />
Seed: The Seed for the map(optional).<br />
Starting point factor: Factor for number of different high/lows(optional).<br />
Resolution: Relation of Size to Tiles/Values(optional).<br />

## Example:

require("lovehigh.lovehigh")<br />
<br />
function love.load()<br />
    Map = lovehigh.newMap(512, 8, 2, 9742, 1)<br />
end<br />
<br />
function love.draw()<br />
    for y, row in pairs(Map) do<br />
        for x, content in pairs(row) do<br />
            love.graphics.setColor(256*content, 0, 256*(1-content), 256)<br />
            love.graphics.rectangle("fill", x, y, 1, 1)<br />
        end<br />
    end<br />
end<br />


