## Usage

### `mapgen.generate(width, height, smoothness, values)`
Generates a new terrain.

Arguments:
1. `width`: The width of the terrain to generate.
2. `height`: The height of the terrain to generate.
3. `smoothness`: The number of times to iterate over and smooth the terrain.
   - This should be an integer >= 0.
   - If `smoothness` is a small value, the terrain will be more noisy. This is good for small terrains, but can be chaotic for large ones.
   - If `smoothness` is a large value, the terrain will be more smoothly-bordered. This is great for large terrains, but can result in overly-simplified small terrains.
4. `values`: A dictionary of terrain values (characters, text, objects, doesn't matter!) paired to their relative likelihoods to appear.
   - This should be formatted as so: `{*value*: *likelihood*, *value*: *likelihood*, ...}`
   - The likelihoods to appear are all relative -- they don't have to add up to 1 (or 100, for that matter). One could write a `values` dictionary like so: `{"#": 3, "%": 2}` and it would only mean that "%" is 2/3 as likely to appear as "#".

### `mapgen.display_terrain(terrain)`
Displays a terrain on the console.

Argument:
1. `terrain`: The terrain to display. 