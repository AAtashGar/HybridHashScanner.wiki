Welcome to the HybridHashScanner wiki!
<html>
<body>
<!--StartFragment--><h1 id="hybridhashscanner-wiki" class="atx">HybridHashScanner Wiki</h1>
<h2 id="introduction" class="atx">Introduction</h2>
<p>HybridHashScanner is a command-line utility engineered for security analysts to perform hash-based threat intelligence lookups across multiple services: MISP, CIRCL Hashlookup, OTX, Kaspersky, and VirusTotal. It leverages a modular architecture with SQLite caching, multithreading, and optional Tor integration to enhance performance and anonymity.</p>
<h3 id="key-features" class="atx">Key Features</h3>
<ul>
<li><strong>Multi-Service Integration</strong>: Queries diverse threat intelligence platforms.</li>
<li><strong>Hash Type Detection</strong>: Identifies MD5, SHA1, SHA256, and SHA512 hashes.</li>
<li><strong>Caching</strong>: Uses SQLite to store results, reducing API calls.</li>
<li><strong>Multithreading</strong>: Employs worker threads for OTX and VirusTotal with rate limit management.</li>
<li><strong>Tor Support</strong>: Routes VirusTotal queries through Tor for anonymity.</li>
<li><strong>Operational Modes</strong>: Normal, quick, and extra modes for varied workflows.</li>
<li><strong>Output</strong>: JSON file storage and tabulated terminal summaries.</li>
</ul>
<p>This document provides an in-depth technical analysis of the tool’s components, usage, and functionality.</p>
<hr>
<h2 id="installation-and-setup" class="atx">Installation and Setup</h2>
<h3 id="prerequisites" class="atx">Prerequisites</h3>
<ul>
<li><strong>Python 3.x</strong>: Core runtime environment.</li>
<li><strong>Tor</strong>: Optional, for anonymous VirusTotal queries via SOCKS5 proxy.</li>
</ul>
<h3 id="installing-dependencies" class="atx">Installing Dependencies</h3>
<p>Install required libraries:</p>
<pre><code class="fenced-code-block">pip install pymisp requests tabulate pyfiglet colorama stem</code></pre>
<h3 id="configuration" class="atx">Configuration</h3>
<p>Initial execution triggers a configuration prompt:</p>
<ul>
<li><strong>MISP</strong>: URL (e.g., <code>https://127.0.0.1/</code>) and API Key.</li>
<li><strong>OTX</strong>: API Key for AlienVault OTX.</li>
<li><strong>VirusTotal</strong>: Comma-separated API Keys for load balancing.</li>
<li><strong>Kaspersky</strong>: API Key for OpenTIP.</li>
<li><strong>Cache DB</strong>: SQLite database path (default: <code>cache.db</code>).</li>
<li><strong>Tor Path</strong>: Optional path to Tor executable.</li>
</ul>
<p>Settings are persisted in <code>config.json</code>.</p>
<hr>
<h2 id="usage" class="atx">Usage</h2>
<h3 id="command-line-options" class="atx">Command-Line Options</h3>

Switch | Functionality
-- | --
-directory <path> | Directory containing hash files (CSV/TXT).
-file_type <type> | Specifies file type (csv or txt), mandatory with -directory.
-hash <hash> | Direct hash input for single lookup (e.g., 0123456789abcdef0123456789abcdef).
-output <file> | JSON output file (default: results.json).
-v, --verbose | Enables detailed logging output.
-service <name> | Target service: misp, hashlookup, otx, kaspersky, virustotal, all (default: all).
--view <hash> | Retrieves full cached results for a hash.
--vt_view <hash> | Retrieves only VirusTotal cached results for a hash.
--vt_confirm | Confirms found hashes in VirusTotal (normal/extra modes).
-q, --quick | Sequential checks with VirusTotal confirmation via Tor.
-e, --extra | Multi-phase checks with interactive prompts.


<h3 id="examples" class="atx">Examples</h3>
<ol>
<li><p><strong>Single Hash Lookup:</strong></p>
<pre><code class="fenced-code-block">python HybridHashScanner.py -hash 0123456789abcdef0123456789abcdef -v</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="fenced-code-block">[+] Searching in MISP for 0123456789abcdef0123456789abcdef...
[+] MISP search done for 0123456789abcdef0123456789abcdef
[+] Results saved to &#39;results.json&#39; and cached in &#39;cache.db&#39;.
+----------+------+------------+-----+-----------+------------+
| Hash     | MISP | Hashlookup | OTX | Kaspersky | VirusTotal |
+----------+------+------------+-----+-----------+------------+
| 0123456… | No   | No         | No  | No        | No         |
+----------+------+------------+-----+-----------+------------+</code></pre>
</li>
<li><p><strong>Batch Processing (CSV):</strong></p>
<pre><code class="fenced-code-block">python HybridHashScanner.py -directory ./hashes -file_type csv -service otx</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="fenced-code-block">[+] Estimated time to complete: 0 hours 0 minutes 1 seconds
[+] Processing 3 hash(es) in normal mode...
[+] Results saved to &#39;results.json&#39; and cached in &#39;cache.db&#39;.
+----------+------+------------+-----+-----------+------------+
| Hash     | MISP | Hashlookup | OTX | Kaspersky | VirusTotal |
+----------+------+------------+-----+-----------+------------+
| abc123…  | No   | No         | Yes | No        | No         |
| def456…  | No   | No         | No  | No        | No         |
| ghi789…  | No   | No         | Yes | No        | No         |
+----------+------+------------+-----+-----------+------------+</code></pre>
</li>
<li><p><strong>Quick Mode:</strong></p>
<pre><code class="fenced-code-block">python HybridHashScanner.py -directory ./hashes -file_type txt -q</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="fenced-code-block">[+] Estimated time to complete: 0 hours 0 minutes 30 seconds
[+] Processing 3 hash(es) in quick mode...
[+] Quick mode results:
[+] Found in cache: 0
[+] Found in misp: 1
[+] Found in hashlookup: 0
[+] Found in otx: 1
[+] Found in kaspersky: 0
[+] Not found: 1
[+] Starting Tor...
[+] Tor is fully bootstrapped!
[+] Tor stopped.
[+] Results saved to &#39;results.json&#39; and cached in &#39;cache.db&#39;.</code></pre>
</li>
</ol>
<hr>
<h2 id="code-structure" class="atx">Code Structure</h2>
<h3 id="main-components" class="atx">Main Components</h3>
<ul>
<li><strong>Configuration</strong>: <code>load_config</code>, <code>save_config</code>, <code>get_user_input</code>, <code>initialize_config</code></li>
<li><strong>Hash Processing</strong>: <code>detect_hash_type</code>, <code>extract_hashes_from_directory</code></li>
<li><strong>Caching</strong>: <code>check_cache</code>, <code>save_to_cache</code></li>
<li><strong>Service Queries</strong>: <code>search_misp</code>, <code>search_circl_hashlookup</code>, <code>search_otx</code>, <code>search_kaspersky</code>, <code>search_virustotal</code></li>
<li><strong>Workers</strong>: <code>otx_worker</code>, <code>vt_worker</code>, <code>start_otx_worker</code>, <code>start_vt_worker</code></li>
<li><strong>Tor</strong>: <code>start_tor</code>, <code>stop_tor</code></li>
<li><strong>Logic</strong>: <code>process_hashes</code>, <code>calculate_estimated_time</code></li>
<li><strong>Output</strong>: <code>save_to_json</code>, <code>print_summary_table</code></li>
</ul>
<hr>
<h2 id="detailed-explanations" class="atx">Detailed Explanations</h2>
<h3 id="configuration-management" class="atx">Configuration Management</h3>
<p>The tool uses a JSON-based configuration stored in <code>config.json</code>. The <code>initialize_config</code> function checks for its existence, prompting for input if absent. Configuration parameters are globally accessed as <code>MISP_URL</code>, <code>OTX_API_KEY</code>, etc.</p>
<p><strong>Example Config:</strong></p>
<pre><code class="fenced-code-block language-json">{
    &quot;misp_url&quot;: &quot;https://127.0.0.1/&quot;,
    &quot;misp_key&quot;: &quot;your_misp_key&quot;,
    &quot;otx_key&quot;: &quot;your_otx_key&quot;,
    &quot;vt_keys&quot;: [&quot;key1&quot;, &quot;key2&quot;],
    &quot;kaspersky_key&quot;: &quot;your_kaspersky_key&quot;,
    &quot;cache_db&quot;: &quot;cache.db&quot;,
    &quot;tor_path&quot;: &quot;/usr/bin/tor&quot;
}</code></pre>
<h3 id="hash-detection" class="atx">Hash Detection</h3>
<p>The <code>detect_hash_type</code> function uses regex (<code>^[0-9a-fA-F]+$</code>) and length checks:</p>
<ul>
<li><strong>MD5</strong>: 32 characters</li>
<li><strong>SHA1</strong>: 40 characters</li>
<li><strong>SHA256</strong>: 64 characters</li>
<li><strong>SHA512</strong>: 128 characters</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="fenced-code-block language-python">print(detect_hash_type(&quot;0123456789abcdef0123456789abcdef&quot;))  # Output: md5
print(detect_hash_type(&quot;invalid!&quot;))  # Output: invalid</code></pre>
<h3 id="cache-management" class="atx">Cache Management</h3>
<p>An SQLite database (<code>cache.db</code>) stores results with a composite primary key (<code>hash</code>, <code>hash_type</code>). The <code>check_cache</code> function retrieves JSON-serialized results, while <code>save_to_cache</code> upserts new entries.</p>
<p><strong>Schema:</strong></p>
<pre><code class="fenced-code-block language-sql">CREATE TABLE cache (
    hash TEXT,
    hash_type TEXT,
    result TEXT,
    PRIMARY KEY (hash, hash_type)
);</code></pre>
<h3 id="service-integrations" class="atx">Service Integrations</h3>
<h4 id="misp" class="atx">MISP</h4>
<p>Uses <code>pymisp</code> to query attributes by hash type. Returns a list of attributes if found.</p>
<h4 id="circl-hashlookup" class="atx">CIRCL Hashlookup</h4>
<p>Queries <code>https://hashlookup.circl.lu/lookup/&lt;type&gt;/&lt;hash&gt;</code> for MD5, SHA1, or SHA256. Returns JSON metadata or <code>None</code> on 404.</p>
<h4 id="otx" class="atx">OTX</h4>
<p>Queries OTX API with rate limiting (10,000 requests/hour). Returns pulse data if associated.</p>
<h4 id="kaspersky" class="atx">Kaspersky</h4>
<p>Queries OpenTIP API, returning file status if not &quot;Clean&quot;.</p>
<h4 id="virustotal" class="atx">VirusTotal</h4>
<p>Uses multiple API keys with rate limiting (4 requests/minute). Returns filtered results (<code>last_analysis_stats</code>, <code>tags</code>, <code>names</code>).</p>
<p><strong>Example Output (VirusTotal):</strong></p>
<pre><code class="fenced-code-block language-json">{
    &quot;last_analysis_stats&quot;: {&quot;malicious&quot;: 5, &quot;undetected&quot;: 60},
    &quot;tags&quot;: [&quot;trojan&quot;, &quot;malware&quot;],
    &quot;names&quot;: [&quot;Trojan.Win32.Agent&quot;]
}</code></pre>
<h3 id="multithreading-and-rate-limiting" class="atx">Multithreading and Rate Limiting</h3>
<ul>
<li><strong>OTX Worker</strong>: Processes <code>otx_queue</code> with a 3600/10000-second delay.</li>
<li><strong>VirusTotal Worker</strong>: Processes <code>vt_queue</code> with a 60/4-second delay.
Threads are daemonized and started via <code>start_otx_worker</code> and <code>start_vt_worker</code>.</li>
</ul>
<h3 id="tor-integration" class="atx">Tor Integration</h3>
<p>The <code>start_tor</code> function launches Tor with SOCKS5 (port 9150) and ControlPort (9151), ensuring full bootstrapping. <code>search_virustotal</code> uses proxies when enabled.</p>
<h3 id="operational-modes" class="atx">Operational Modes</h3>
<h4 id="normal-mode" class="atx">Normal Mode</h4>
<p>Queries specified services concurrently, leveraging workers for OTX and VirusTotal.</p>
<h4 id="quick-mode" class="atx">Quick Mode</h4>
<p>Sequentially checks cache, MISP, Hashlookup, OTX, and Kaspersky. Found hashes are confirmed in VirusTotal via Tor.</p>
<h4 id="extra-mode" class="atx">Extra Mode</h4>
<ul>
<li><strong>Phase 1</strong>: MISP, Hashlookup, OTX.</li>
<li><strong>Phase 2</strong>: Kaspersky for unfound hashes (user-prompted).</li>
<li><strong>Phase 3</strong>: VirusTotal for remaining unfound hashes (user-prompted).</li>
</ul>
<p><strong>Example (Extra Mode):</strong></p>
<pre><code class="fenced-code-block">[+] Processed 5 hashes in phase 1:
[+] Found in MISP: 1
[+] Found in CIRCL Hashlookup: 0
[+] Found in OTX: 2
[+] Not found in any service (phase 1): 2
[+] Do you want to check the 2 not found hashes in OpenTIP Kaspersky? (yes/no): yes
[+] Found in Kaspersky: 1
[+] Not found in Kaspersky: 1
[+] Do you want to check the 1 not found hashes in VirusTotal? (yes/no): yes</code></pre>
<h3 id="output-and-reporting" class="atx">Output and Reporting</h3>
<p>Results are stored in JSON and summarized in a tabulated format using <code>tabulate</code>.</p>
<p><strong>Example JSON:</strong></p>
<pre><code class="fenced-code-block language-json">{
    &quot;abc123...&quot;: {&quot;otx&quot;: {&quot;pulse_info&quot;: {&quot;count&quot;: 1}}},
    &quot;def456...&quot;: {}
}</code></pre>
<hr>
<h2 id="advanced-topics" class="atx">Advanced Topics</h2>
<h3 id="customization" class="atx">Customization</h3>
<p>Add new services by defining a <code>search_&lt;service&gt;</code> function and integrating it into <code>process_hashes</code>.</p>
<h3 id="troubleshooting" class="atx">Troubleshooting</h3>
<ul>
<li><strong>API Errors</strong>: Verify keys in <code>config.json</code>.</li>
<li><strong>Tor Failure</strong>: Check <code>tor_path</code> and network connectivity.</li>
<li><strong>Rate Limits</strong>: Adjust worker sleep times.</li>
</ul>
<hr>
<h2 id="conclusion" class="atx">Conclusion</h2>
<p>HybridHashScanner provides a robust, extensible framework for hash analysis, balancing performance and usability through caching, multithreading, and flexible modes.</p>
<!--EndFragment-->
</body>
</html>