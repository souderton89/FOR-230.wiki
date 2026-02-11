<html>
<body>
<!--StartFragment--><h2 data-start="190" data-end="215">Mounting the E01 Image</h2>
<p data-start="217" data-end="280">Before analyzing artifacts, the forensic image must be mounted.</p>
<ol data-start="282" data-end="455">
<li data-start="282" data-end="305">
<p data-start="285" data-end="305">Open <strong data-start="290" data-end="304">FTK Imager</strong>.</p>
</li>
<li data-start="306" data-end="345">
<p data-start="309" data-end="345">Select <strong data-start="316" data-end="344">File → Add Evidence Item</strong>.</p>
</li>
<li data-start="346" data-end="371">
<p data-start="349" data-end="371">Choose <strong data-start="356" data-end="370">Image File</strong>.</p>
</li>
<li data-start="372" data-end="399">
<p data-start="375" data-end="399">Select <code data-start="382" data-end="398">SimpleCase.E01</code>.</p>
</li>
<li data-start="400" data-end="455">
<p data-start="403" data-end="455">Expand the image to view partitions and directories.</p>
</li>
</ol>
<p data-start="457" data-end="612">The <code data-start="461" data-end="467">.E01</code> file is a full disk image and cannot be parsed directly by artifact tools such as Rifiuti or RBCmd. The image must be mounted and browsed first.</p>
<hr data-start="614" data-end="617">
<h2 data-start="619" data-end="646">Locating the Recycle Bin</h2>
<p data-start="648" data-end="708">The Recycle Bin is located at the root of the mounted drive:</p>
<pre class="overflow-visible! px-0!" data-start="710" data-end="733"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>D:\</span><span><span class="hljs-variable">$Recycle</span></span><span>.Bin
</span></span></code></div></div></pre>
<p data-start="735" data-end="788">It is a hidden system folder. From command line, use:</p>
<pre class="overflow-visible! px-0!" data-start="790" data-end="804"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">dir</span></span><span> /a
</span></span></code></div></div></pre>
<p data-start="806" data-end="856">Inside <code data-start="813" data-end="827">$Recycle.Bin</code>, each user has a SID folder:</p>
<pre class="overflow-visible! px-0!" data-start="858" data-end="901"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>S-1-5-21-...-1000
S-1-5-21-...-1001
</span></span></code></div></div></pre>
<p data-start="903" data-end="963">Deleted files are stored inside the correct user SID folder.</p>
<hr data-start="965" data-end="968">
<h2 data-start="970" data-end="994">Identifying Bob’s SID</h2>
<p data-start="996" data-end="1080">To determine which SID belongs to user Bob, the SOFTWARE registry hive was examined.</p>
<p data-start="1082" data-end="1096">Load the hive:</p>
<pre class="overflow-visible! px-0!" data-start="1098" data-end="1164"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>reg </span><span><span class="hljs-built_in">load</span></span><span> HKLM\TempHive D:\Windows\System32\Config\SOFTWARE
</span></span></code></div></div></pre>
<p data-start="1166" data-end="1188">Query the ProfileList:</p>
<pre class="overflow-visible! px-0!" data-start="1190" data-end="1274"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>reg query </span><span><span class="hljs-string">"HKLM\TempHive\Microsoft\Windows NT\CurrentVersion\ProfileList"</span></span><span> /s
</span></span></code></div></div></pre>
<p data-start="1276" data-end="1294">The entry showing:</p>
<pre class="overflow-visible! px-0!" data-start="1296" data-end="1336"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-variable">ProfileImagePath</span></span><span>    </span><span><span class="hljs-built_in">C</span></span><span><span class="hljs-operator">:</span></span><span>\</span><span><span class="hljs-variable">Users</span></span><span>\</span><span><span class="hljs-variable">Bob</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1338" data-end="1353">corresponds to:</p>
<pre class="overflow-visible! px-0!" data-start="1355" data-end="1409"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>S-1-5-21-2892317271-3765442158-3185370457-1001
</span></span></code></div></div></pre>
<p data-start="1411" data-end="1421">Therefore:</p>
<p data-start="1423" data-end="1475">Bob’s SID = <code data-start="1435" data-end="1454">S-1-5-21-...-1001</code><br data-start="1454" data-end="1457">
Bob’s RID = <code data-start="1469" data-end="1475">1001</code></p>
<p data-start="1477" data-end="1493">Unload the hive:</p>
<pre class="overflow-visible! px-0!" data-start="1495" data-end="1527"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">reg</span></span><span> unload HKLM\TempHive
</span></span></code></div></div></pre>
<hr data-start="1529" data-end="1532">
<h2 data-start="1534" data-end="1566">Understanding $I and $R Files</h2>
<p data-start="1568" data-end="1592">Inside Bob’s SID folder:</p>
<pre class="overflow-visible! px-0!" data-start="1594" data-end="1635"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>D:\</span><span><span class="hljs-variable">$Recycle</span></span><span>.Bin\S-1-5-21-...-1001
</span></span></code></div></div></pre>
<p data-start="1637" data-end="1662">Two types of files exist:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
File Type | Purpose
-- | --
$Ixxxxx | Metadata (original path, size, deletion time)
$Rxxxxx | Actual deleted file content

</div></div>
<p data-start="4180" data-end="4241">Always confirm the time zone explicitly from the tool output.</p><!--EndFragment-->
</body>
</html>