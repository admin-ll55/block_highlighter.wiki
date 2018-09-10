### First, open a set's configuration file:<br>
<blockquote>data\blockhighlighter\tags\blocks\s<code>0-8</code>\blocks.json</blockquote>
<code>e.g.: "data\blockhighlighter\tags\blocks\s8\blocks.json"</code>

### Then, you will see the block names inside the "values" array:
<blockquote>"minecraft:chest",<br>
"minecraft:trapped_chest",<br>
"minecraft:ender_chest"</blockquote>

### Next modify those values to the blocks you want like this:
<blockquote>"minecraft:diamond_ore",<br>
"#blockhighlighter:s4/blocks"</blockquote>
<code>In addition, you can do "multi-casting". Just don't do "self referencing".</code>

### Last reload the world.