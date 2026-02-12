<html>
<body>
<!--StartFragment--><h1 data-start="140" data-end="184">🔄 Buffer Circular – Historial de Comandos</h1>
<p data-start="186" data-end="290">El historial de Eafitos está implementado como un <strong data-start="236" data-end="255">buffer circular</strong> (también llamado <em data-start="273" data-end="288">cola circular</em>).</p>
<h2 data-start="292" data-end="306">📌 ¿Qué es?</h2>
<p data-start="308" data-end="406">Es un <strong data-start="314" data-end="340">arreglo de tamaño fijo</strong> que se reutiliza de forma circular usando el operador módulo <code data-start="402" data-end="405">%</code>.</p>
<pre class="overflow-visible! px-0!" data-start="408" data-end="440"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-c"><span><span><span class="hljs-meta">#<span class="hljs-keyword">define</span></span></span><span> HISTORY_SIZE 10
</span></span></code></div></div></pre>
<p data-start="442" data-end="475">Internamente se maneja algo como:</p>
<pre class="overflow-visible! px-0!" data-start="477" data-end="537"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-c"><span><span><span class="hljs-type">char</span></span><span> *history[HISTORY_SIZE];
</span><span><span class="hljs-type">int</span></span><span> history_index = </span><span><span class="hljs-number">0</span></span><span>;
</span></span></code></div></div></pre>
<hr data-start="539" data-end="542">
<h2 data-start="544" data-end="565">⚙️ ¿Cómo funciona?</h2>
<p data-start="567" data-end="607">Cada vez que se agrega un nuevo comando:</p>
<pre class="overflow-visible! px-0!" data-start="609" data-end="689"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-c"><span><span>history[history_index % HISTORY_SIZE] = nuevo_comando;
history_index++;
</span></span></code></div></div></pre>
<h3 data-start="691" data-end="715">🔎 ¿Qué hace el <code data-start="711" data-end="714">%</code>?</h3>
<p data-start="717" data-end="795">El operador módulo hace que el índice vuelva a empezar cuando llega al límite.</p>
<p data-start="797" data-end="805">Ejemplo:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Comando | history_index | Posición real
-- | -- | --
1 | 0 | 0 % 10 = 0
2 | 1 | 1 % 10 = 1
... | ... | ...
10 | 9 | 9 % 10 = 9
11 | 10 | 10 % 10 = 0
12 | 11 | 11 % 10 = 1

</div></div>
<p data-start="1155" data-end="1213">👉 Cuando se llena, vuelve a escribir desde la posición 0.</p>
<hr data-start="1215" data-end="1218">
<h2 data-start="1220" data-end="1257">🔄 ¿Por qué es un buffer circular?</h2>
<p data-start="1259" data-end="1266">Porque:</p>
<ul data-start="1268" data-end="1457">
<li data-start="1268" data-end="1288">
<p data-start="1270" data-end="1288">Tiene tamaño fijo.</p>
</li>
<li data-start="1289" data-end="1314">
<p data-start="1291" data-end="1314">No crece dinámicamente.</p>
</li>
<li data-start="1315" data-end="1342">
<p data-start="1317" data-end="1342">No falla cuando se llena.</p>
</li>
<li data-start="1343" data-end="1396">
<p data-start="1345" data-end="1396">Sobrescribe automáticamente el comando más antiguo.</p>
</li>
<li data-start="1397" data-end="1457">
<p data-start="1399" data-end="1457">Siempre escribe dentro del rango <code data-start="1432" data-end="1456">[0 ... HISTORY_SIZE-1]</code>.</p>
</li>
</ul>
<p data-start="1459" data-end="1496">El más viejo se pisa automáticamente.</p>
<hr data-start="1498" data-end="1501">
<h2 data-start="1503" data-end="1549">🧠 ¿Por qué usarlo en un Sistema Operativo?</h2>
<h3 data-start="1551" data-end="1579">✅ Evita fugas de memoria</h3>
<p data-start="1580" data-end="1654">No se hace <code data-start="1591" data-end="1599">malloc</code> infinito.<br>
Siempre se reutilizan las mismas posiciones.</p>
<h3 data-start="1656" data-end="1694">✅ Control total del uso de memoria</h3>
<p data-start="1695" data-end="1732">Ideal para sistemas operativos donde:</p>
<ul data-start="1733" data-end="1799">
<li data-start="1733" data-end="1758">
<p data-start="1735" data-end="1758">La memoria es limitada.</p>
</li>
<li data-start="1759" data-end="1799">
<p data-start="1761" data-end="1799">Se requiere comportamiento predecible.</p>
</li>
</ul>
<h3 data-start="1801" data-end="1822">✅ Eficiencia O(1)</h3>
<p data-start="1823" data-end="1867">Insertar un comando cuesta tiempo constante.</p>
<hr data-start="1869" data-end="1872">
<h2 data-start="1874" data-end="1893">🎯 Ventaja clave</h2>
<p data-start="1895" data-end="1932">Un vector normal crecería sin límite.</p>
<p data-start="1934" data-end="1953">El buffer circular:</p>
<ul data-start="1954" data-end="2057">
<li data-start="1954" data-end="1995">
<p data-start="1956" data-end="1995">Mantiene solo los últimos <code data-start="1982" data-end="1985">N</code> comandos.</p>
</li>
<li data-start="1996" data-end="2032">
<p data-start="1998" data-end="2032">Mantiene uso constante de memoria.</p>
</li>
<li data-start="2033" data-end="2057">
<p data-start="2035" data-end="2057">Es simple y eficiente.</p>
</li>
</ul>
<hr data-start="2059" data-end="2062">
<p data-start="2064" data-end="2193">Si quieres, también puedo explicarte cómo documentar visualmente el diagrama de memoria para la Wiki con un esquema gráfico tipo:</p>
<pre class="overflow-visible! px-0!" data-start="2195" data-end="2272"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-attr">[ cmd1 ]</span></span><span><span class="hljs-selector-attr">[ cmd2 ]</span></span><span><span class="hljs-selector-attr">[ cmd3 ]</span></span><span><span class="hljs-selector-attr">[ ... ]</span></span><span><span class="hljs-selector-attr">[ cmd10 ]</span></span><span>
     ↑
  siguiente escritura
</span></span></code></div></div></pre>
<p data-start="2274" data-end="2325" data-is-last-node="" data-is-only-node="">Eso queda muy profesional en documentación</p><!--EndFragment-->
</body>
</html>