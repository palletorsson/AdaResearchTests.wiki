<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>Random Decay Objects</h1>
<h2>Overview</h2>
<p>The <strong>RandomDecayObjects.gd</strong> script generates a <strong>grid of objects</strong> (such as prisms) that <strong>decay randomly</strong> when the player grabs a specific object (<code inline="">grab_paper</code>). The decay effect applies small <strong>random rotations and position shifts</strong> to objects within the grid.</p>
<ul>
<li><strong>Grid-based object spawning</strong></li>
<li><strong>Random decay effect only when grabbed</strong></li>
<li><strong>Uses small rotation and position shifts</strong></li>
<li><strong>Stops decaying when the object is released</strong></li>
</ul>
<p>This system is useful for simulations, procedural variations, and artistic exploration of small changes in randomness.</p>
<hr>
<h2>📂 Script: <code inline="">RandomDecayObjects.gd</code></h2>
<h3>🛠️ Exported Variables</h3>

Variable | Type | Description
-- | -- | --
grid_size | Vector2i | The number of objects in the X and Z directions. Default: (9,9).
spacing | float | The space between grid elements. Default: 0.021.
object_scene | PackedScene | The scene that will be instantiated (e.g., a prism).
offset | float | The amount of X and Z offset applied to the whole grid. Default: 0.085.


<hr>
<h2>🛠️ Potential Improvements</h2>
<ul>
<li><strong>Make decay speed adjustable</strong> (via an export variable).</li>
<li><strong>Allow different decay behaviors</strong> (e.g., scaling down instead of rotating).</li>
<li><strong>Use <code inline="">TimerHelper.gd</code></strong> for timed decay instead of <code inline="">_process()</code>.</li>
<li><strong>Implement a reset function</strong> to regenerate the grid on demand.</li>
<li><strong>Use <code inline="">GridHelper.gd</code></strong> for more flexible positioning logic.</li>
</ul>
<hr>
<h3>📜 License</h3>
<p>This project is released under the MIT License.</p>
<hr>
<h2>📣 Contributors</h2>
<ul>
<li><strong>[Your Name]</strong> – Lead Developer</li>
<li><strong>[Other Contributors]</strong> – Contributors to this feature</li>
</ul>
<hr>
<p>This Markdown file is <strong>GitHub Wiki-ready</strong> and can be added to your repository under <code inline="">/wiki</code> or as <code inline="">README.md</code>. Let me know if you want modifications! 🚀</p></body></html><!--EndFragment-->
</body>
</html>