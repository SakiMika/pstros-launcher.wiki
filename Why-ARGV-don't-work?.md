<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 1 []"><span>Why doesn't the TWiLight Menu++ Release build work?</span></h2><p><span>The current </span><strong><span>TWiLight Menu++ v27.24.1 Release/Stable build</span></strong><span> does not contain the Custom Launcher extension mechanism required by this PSTROS integration.</span></p><p><span>PSTROS uses:</span></p><pre><code class="language-text"><span>/_nds/TWiLightMenu/extras/config.jar.ini</span></code></pre><p><span>to define the following behavior:</span></p><pre><code class="language-text"><span>*.jar
   ↓
open with pstro_launcher.nds
   ↓
pass the selected JAR path through ARGV</span></code></pre><p><span>However, in </span><strong><span>v27.24.1 Stable</span></strong><span>, the file browser still filters files using the extensions supported by that version. </span><code dir="ltr"><span>.jar</span></code><span> is not part of that supported set.</span></p><p><span>As a result, the JAR is filtered out </span><strong><span>before PSTROS is ever launched</span></strong><span>.</span></p><p><span>The resulting behavior is:</span></p><pre><code class="language-text"><span>config.jar.ini exists
pstro_launcher.nds exists
game.jar exists
        ↓
TWiLight v27.24.1
        ↓
.jar is not a supported browser extension
        ↓
game.jar is hidden</span></code></pre><p><span>It is therefore not a case of the JAR appearing and failing to launch.</span></p><p><span>TWiLight Menu++ documentation also notes that files using unsupported extensions may not appear in the file browser.</span></p><h3><span>Why does the Nightly build work?</span></h3><p><span>Newer </span><strong><span>Nightly builds</span></strong><span> include TWiLight Menu++'s </span><strong><span>Custom Launchers</span></strong><span> system.</span></p><p><span>Current source contains support for:</span></p><pre><code class="language-text"><span>config.&lt;extension&gt;.ini</span></code></pre><p><span>and a dedicated launch path:</span></p><pre><code class="language-cpp"><span>launchWithConfig(...)</span></code></pre><p><span>This allows:</span></p><pre><code class="language-text"><span>config.jar.ini</span></code></pre><p><span>to register </span><code dir="ltr"><span>.jar</span></code><span> as an externally handled file type. TWiLight can then display the JAR and pass its path to PSTROS when selected.</span></p><p><span>The Nightly launch flow therefore becomes:</span></p><pre><code class="language-text"><span>game.jar
   ↓
TWiLight detects config.jar.ini
   ↓
JAR appears in the browser
   ↓
LAUNCHER_PATH is loaded
   ↓
pstro_launcher.nds starts
   ↓
ARG=%PATH%
   ↓
PSTROS receives the selected JAR path</span></code></pre><p><span>This functionality belongs to </span><strong><span>TWiLight Menu++ itself</span></strong><span>, not nds-bootstrap. nds-bootstrap is the lower-level loader used after the frontend has already decided what should be launched.</span></p><h3><span>Summary</span></h3>
Version | .jar via config.jar.ini
-- | --
TWiLight Menu++ v27.24.1 Release | ❌ Not supported
Newer Nightly with Custom Launchers | ✅ Supported
nds-bootstrap v2.16.0 | Does not control whether .jar appears in the browser

<p><span>Therefore, </span><strong><span>PSTROS Launcher currently requires a TWiLight Menu++ Nightly build that includes Custom Launcher support</span></strong><span>. Updating nds-bootstrap alone while keeping TWiLight Menu++ v27.24.1 will not enable JAR browsing.</span></p><!--EndFragment-->
</body>
</html>