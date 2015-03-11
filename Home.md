# Welcome to the CrystalEggFactory wiki!

***

This Wiki is a work in-progress. As more information becomes available, we will update this main page as a directory to the rest of the wiki pages!

<hr />
<h2>What Is CrystalEggFactory?</h2><br />
<p>CrystalEggFactory is an open-source plugin designed to grant ops(by default) the ability
   to create spawn eggs that do <em>not</em> have the ability to change spawners. <i>(A Minecraft 1.8 Feature)</i>
   <br />
   By default, normal spawn eggs (from creative mode) <strong>will</strong> have the ability to change
   spawners, it is only the eggs spawned in from this plugin that will not have the ability to change spawners.
</p><hr />
<h2>Why Create Such A Plugin?</h2><br />
<p>This plugin is particularly helpful for 1.8 <a href="http://www.minecraftforum.net/forums/minecraft-discussion/discussion/133091-what-does-vanilla-mean" target="_blank">semi-vanilla</a>
   Minecraft servers that like the idea of giving their players spawn eggs, but don't like
   the idea of their players changing spawners. Some think this new 1.8 feature of changing spawners with
   spawn eggs is too overpowered, too anti-vanilla; using this plugin is a counter-measure to that feature.
</p><hr />
<h2>Do 'Normal' Spawn Eggs Still Change Spawners?</h2><br />
<p>Yes and no, this plugin was originally created with the intention of not nerfing already-existing
   spawn-eggs, however that isn't to say you can't ban them all if you wanted too. This can be
   done by CrystalEggFactory's Egg-Ban function, by either specifying a specific world (world being
   overworld / end / nether) to ban all spawn-eggs in, or by specifying a pair of x/z coordinates
   in a specific world to ban all spawn-eggs in.  With the ability to either ban all eggs, 
   or just keep CrystalEggs from working on spawners, the choice is yours. <br /></p>
   <p><b>So How Does The Plugin Tell The Difference Between Normal Spawn Eggs, And Nerfed Spawn Eggs?</b></p>
   <pre>   The nerfed spawn eggs are distinctly marked by having an enchantment on them.</pre>
<hr />
<h2>CrystalEggFactory Commands &amp; A How-To</h2><br />
<p><ol type="I">
   <li>/egg &lt;mob-type&gt; &lt;amount&gt;
      <ul>
        <li>Places the specified amount of the specified mob-type spawn-egg in your inventory</li>
      </ul>
   </li>
   <li>/egglist
      <ul>
         <li>Displays a list of all the spawn eggs, and the many mob-type attribute aliases they each contain</li>
      </ul>
   </li>
   <li>/eggbanworld &lt;<b>world-type: </b>overworld / nether / end&gt; &lt;true / false&gt;
      <ul>
         <li>Disable or enable the use of all spawn eggs (by non-ops) in a specified world</li>
      </ul>
   </li>
   <li>/eggban &lt;x1&gt; &lt;z1&gt; &lt;x2&gt; &lt;z2&gt; &lt;ID_Name&gt;
      <ul>
         <li>Bans the use of all spawn-eggs between (x1, z1) through (x2, z2)</li>
         <li>The ban <em>only</em> applies in the world (overworld / nether / end) where you
              execute the command</li>
         <li>Assigning the banned area an ID_Name will enable you to easily manage multiple banned areas</li>
      </ul>
   </li>
   <li>/eggunban &lt;ID_Name&gt;
      <ul>
         <li>Will remove the banned area that shares the specified ID_Name</li>
      </ul>
   </li>
   <li>/eggbanlist
      <ul>
         <li>Shows whether spawn-eggs are currently banned or not banned in the overworld, nether, and end</li>
         <li>Continues to display all currently banned areas, displaying the corresponding ID_Names, world, and
             pair of x/z coordinates</li>
   </li>
</ol>
</p>
<br />
<h2>Permissions</h2>
<p>By default, all commands listed in this plugin are only accessible by operators.  Operators
are also able to use any spawn egg to change spawners, and are not subject to egg-banned worlds or regions. 
This default option can be changed in the <a href="https://github.com/CrystalCraftMC/CrystalEggFactory/blob/master/src/main/resources/plugin.yml" target="_blank">plugin.yml</a>.
</p><hr />
<h2>Credits</h2><br />
<dl>
   <dt>Project Developers</dt>
      <dd><a href="http://www.spigotmc.org/members/wood.48257/" target="_blank">Alex Woodward</a> 
             <b><i>aka</i></b> Jwood9198</dd>
      <dd>Ivan Frasure <b><i>aka</i></b> Jacc734</dd>
      <dd><a href="http://www.spigotmc.org/members/jflory7.5099/" target="_blank">Justin Flory</a>
             <b><i>aka</i></b> jflory7</dd>
   <dt>Project Support</dt>
      <dd>The fantastic community of <a href="http://crystalcraftmc.com/" target="_blank">CrystalCraftMC</a>
          for helping inspire, and give suggestion to this project.</dd>

</dl>

<h2>Check Out The Project At <a href="https://github.com/CrystalCraftMC/CrystalEggFactory" 
target="_blank">GitHub!</a></h2>
<br />
<p>
<small>This plugin is held under the <a href="http://www.apache.org/licenses/LICENSE-2.0">Apache license 2.0
</a>, &copy;CrystalCraftMC</small></p>