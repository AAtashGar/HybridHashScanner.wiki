<html>
<body>
<!--StartFragment--><h1 id="hybridhashscanner-wiki" class="atx">HybridHashScanner Wiki</h1>
<h2 id="introduction" class="atx">Introduction</h2>
<p>HybridHashScanner is a sophisticated command-line utility tailored for security researchers and analysts who need to perform in-depth hash-based threat intelligence analysis. It integrates with multiple platforms—MISP, CIRCL Hashlookup, OTX, Kaspersky, and VirusTotal—offering a robust solution for identifying potential threats associated with file hashes. The tool is built with a modular architecture, leveraging SQLite caching for efficiency, multithreading for performance optimization, and optional Tor integration for enhanced anonymity during queries.</p>
<h3 id="key-features" class="atx">Key Features</h3>
<ul>
<li><strong>Multi-Service Integration</strong>: Seamlessly queries a variety of threat intelligence platforms to provide comprehensive results.</li>
<li><strong>Hash Type Detection</strong>: Automatically identifies MD5, SHA1, SHA256, and SHA512 hashes based on their length and content.</li>
<li><strong>Caching Mechanism</strong>: Stores query results in an SQLite database to minimize redundant API calls and speed up subsequent lookups.</li>
<li><strong>Multithreaded Processing</strong>: Utilizes worker threads for OTX and VirusTotal queries, with built-in rate limit handling to ensure compliance with API restrictions.</li>
<li><strong>Tor Support</strong>: Enables anonymous lookups for VirusTotal by routing requests through the Tor network, enhancing user privacy.</li>
<li><strong>Operational Modes</strong>: Offers three distinct modes—normal, quick, and extra—each designed for specific use cases and workflows.</li>
<li><strong>Output Flexibility</strong>: Saves detailed results in JSON format and provides tabulated summaries in the terminal for quick review.</li>
</ul>
<p>This Wiki serves as a detailed technical guide, breaking down the tool’s components, explaining its usage in depth, and providing advanced insights into its functionality.</p>
<hr>
<h2 id="installation-and-setup" class="atx">Installation and Setup</h2>
<h3 id="prerequisites" class="atx">Prerequisites</h3>
<p>To use HybridHashScanner effectively, certain software prerequisites must be met:</p>
<ul>
<li><strong>Python 3.x</strong>: The core runtime environment required to execute the script. Ensure you have a version installed (e.g., Python 3.6 or higher) and accessible via the command line.</li>
<li><strong>Tor</strong>: An optional component for users who wish to anonymize VirusTotal queries. Tor must be installed and configured if you plan to use this feature.</li>
</ul>
<h3 id="installing-dependencies" class="atx">Installing Dependencies</h3>
<p>The tool relies on several Python libraries to interact with APIs, format output, and manage Tor connections. Install these dependencies using pip:</p>
<pre><code class="fenced-code-block">pip install pymisp requests tabulate pyfiglet colorama stem</code></pre>
<ul>
<li><code>pymisp</code>: For interacting with MISP instances.</li>
<li><code>requests</code>: For making HTTP requests to APIs like CIRCL Hashlookup and OTX.</li>
<li><code>tabulate</code>: For generating clean, tabulated summaries in the terminal.</li>
<li><code>pyfiglet</code>: For creating ASCII art banners (optional, enhances UI).</li>
<li><code>colorama</code>: For adding colored output to the terminal (cross-platform support).</li>
<li><code>stem</code>: For controlling and monitoring Tor connections.</li>
</ul>
<h3 id="setup-steps" class="atx">Setup Steps</h3>
<ol>
<li><p><strong>Clone the Repository</strong>: Download the source code from GitHub:</p>
<pre><code class="fenced-code-block">git clone https://github.com/AAtashGar/HybridHashScanner.git
cd HybridHashScanner</code></pre>
</li>
<li><p><strong>Install Dependencies</strong>: Run the pip command above to install all required libraries.</p>
</li>
<li><p><strong>(Optional) Configure Tor</strong>: If you plan to use Tor for anonymous VirusTotal queries, install Tor on your system and ensure it’s either in your PATH or its location is specified in <code>config.json</code>.</p>
</li>
</ol>
<hr>
<h2 id="configuration" class="atx">Configuration</h2>
<p>HybridHashScanner relies entirely on a <code>config.json</code> file for its settings, which must be manually created and populated by the user before running the tool. Unlike previous versions, there are no interactive prompts to generate this file during execution—users are responsible for setting it up in advance.</p>
<h3 id="creating-configjson" class="atx">Creating <code>config.json</code></h3>
<p>Place the <code>config.json</code> file in the root directory of the project. This file contains all necessary API keys and configuration settings for the supported services. Below is an example structure with detailed explanations:</p>
<pre><code class="fenced-code-block language-json">{
    &quot;misp_url&quot;: &quot;https://your-misp-instance.com&quot;,
    &quot;misp_key&quot;: &quot;your_misp_api_key&quot;,
    &quot;otx_key&quot;: &quot;your_otx_api_key&quot;,
    &quot;vt_keys&quot;: [&quot;your_vt_api_key1&quot;, &quot;your_vt_api_key2&quot;],
    &quot;kaspersky_key&quot;: &quot;your_kaspersky_api_key&quot;,
    &quot;cache_db&quot;: &quot;cache.db&quot;,
    &quot;tor_path&quot;: &quot;/path/to/tor&quot;
}</code></pre>
<ul>
<li><strong>misp_url</strong>: The full URL of your MISP instance (e.g., <code>https://misp.example.com</code>). This is required for MISP queries and must include the protocol (http or https).</li>
<li><strong>misp_key</strong>: The API key for authenticating with your MISP instance. Obtain this from your MISP user settings.</li>
<li><strong>otx_key</strong>: The API key for AlienVault OTX, available from your OTX account dashboard.</li>
<li><strong>vt_keys</strong>: A list of VirusTotal API keys. Multiple keys can be provided (e.g., <code>[&quot;key1&quot;, &quot;key2&quot;]</code>) to enable load balancing and avoid rate limits.</li>
<li><strong>kaspersky_key</strong>: The API key for Kaspersky’s OpenTIP service, obtainable from Kaspersky’s threat intelligence portal.</li>
<li><strong>cache_db</strong>: The file path to the SQLite database used for caching results. The default is <code>cache.db</code>, stored in the project directory.</li>
<li><strong>tor_path</strong>: The file path to the Tor executable (e.g., <code>/usr/bin/tor</code> on Linux or <code>C:\Tor\tor.exe</code> on Windows). This is optional and only needed if you use the <code>-tor</code> option.</li>
</ul>
<h3 id="handling-unconfigured-services" class="atx">Handling Unconfigured Services</h3>
<p>If a service is not configured in <code>config.json</code> (e.g., a missing or empty key), the tool will not fail or prompt for input. Instead, it will display a notification in the terminal (e.g., <code>[+] MISP not configured, skipping...</code>) and proceed without querying that service. This design ensures smooth operation even with partial configurations.</p>
<hr>
<h2 id="usage" class="atx">Usage</h2>
<h3 id="command-line-options" class="atx">Command-Line Options</h3>
<p>HybridHashScanner provides a range of command-line options to customize its behavior. These options allow users to specify input sources, output destinations, and operational modes. Here’s a detailed breakdown:</p>

Option | Description
-- | --
-directory <path> | Specifies the path to a directory containing hash files in CSV or TXT format. The tool will process all files of the specified type in this directory.
-file_type <type> | Defines the file type to process (csv or txt). This is mandatory when using -directory to indicate how the files should be parsed.
-hash <hash> | Allows direct analysis of a single hash (e.g., 0123456789abcdef0123456789abcdef). Use this for quick, one-off lookups without file input.
-output <file> | Sets the path for the JSON output file where results are saved. Defaults to results.json if not specified.
-v, --verbose | Enables detailed logging output in the terminal, useful for debugging or tracking progress step-by-step.
-service <name> | Specifies which service(s) to query: misp, hashlookup, otx, kaspersky, virustotal, or all. Defaults to all if omitted.
--view <hash> | Retrieves and displays cached results for a specific hash from the SQLite database, bypassing new queries.
--vt_view <hash> | Displays only VirusTotal cached results for a specific hash, narrowing the output to this service.
--vt_confirm | When used with normal or extra modes, confirms any found hashes by rechecking them in VirusTotal.
-q, --quick | Activates quick mode, which sequentially checks services and confirms findings in VirusTotal (optionally via Tor).
-e, --extra | Activates extra mode, which uses a multi-phase approach with user prompts for deeper analysis.
-tor | Enables Tor routing for VirusTotal queries in quick mode, requiring a valid tor_path in config.json.


<h3 id="usage-examples" class="atx">Usage Examples</h3>
<ol>
<li><p><strong>Single Hash Lookup</strong>:</p>
<pre><code class="fenced-code-block">python HybridHashScanner.py -hash 0123456789abcdef0123456789abcdef -v</code></pre>
<ul>
<li><p>Analyzes the provided hash against all configured services.</p>
</li>
<li><p>Verbose mode provides detailed output, such as:</p>
<pre><code class="fenced-code-block">[+] Searching in MISP for 0123456789abcdef0123456789abcdef...
[+] MISP search done for 0123456789abcdef0123456789abcdef
[+] Results saved to &#39;results.json&#39; and cached in &#39;cache.db&#39;.
+----------+------+------------+-----+-----------+------------+
| Hash     | MISP | Hashlookup | OTX | Kaspersky | VirusTotal |
+----------+------+------------+-----+-----------+------------+
| 0123456… | No   | No         | No  | No        | No         |
+----------+------+------------+-----+-----------+------------+</code></pre>
</li>
</ul>
</li>
<li><p><strong>Batch Processing of CSV Files</strong>:</p>
<pre><code class="fenced-code-block">python HybridHashScanner.py -directory ./hashes -file_type csv -service otx</code></pre>
<ul>
<li><p>Processes all CSV files in the <code>./hashes</code> directory, querying only OTX.</p>
</li>
<li><p>Example output:</p>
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
</ul>
</li>
<li><p><strong>Quick Mode with Tor</strong>:</p>
<pre><code class="fenced-code-block">python HybridHashScanner.py -directory ./hashes -file_type txt -q -tor</code></pre>
<ul>
<li><p>Sequentially processes TXT files, checking services in order, and confirms results in VirusTotal via Tor.</p>
</li>
<li><p>Example output:</p>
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
</ul>
</li>
</ol>
<hr>
<h2 id="code-structure" class="atx">Code Structure</h2>
<h3 id="main-components" class="atx">Main Components</h3>
<p>The tool’s codebase is organized into modular components, each handling a specific aspect of functionality:</p>
<ul>
<li><strong>Configuration</strong>: <code>load_config</code> - Loads settings from <code>config.json</code> into memory.</li>
<li><strong>Hash Processing</strong>: <code>detect_hash_type</code>, <code>extract_hashes_from_directory</code> - Identifies hash types and extracts hashes from files.</li>
<li><strong>Caching</strong>: <code>check_cache</code>, <code>save_to_cache</code> - Manages SQLite database interactions for result caching.</li>
<li><strong>Service Queries</strong>: <code>search_misp</code>, <code>search_circl_hashlookup</code>, <code>search_otx</code>, <code>search_kaspersky</code>, <code>search_virustotal</code> - Handles API calls to each service.</li>
<li><strong>Workers</strong>: <code>otx_worker</code>, <code>vt_worker</code>, <code>start_otx_worker</code>, <code>start_vt_worker</code> - Implements multithreading for OTX and VirusTotal.</li>
<li><strong>Tor</strong>: <code>start_tor</code>, <code>stop_tor</code> - Manages Tor integration for anonymous queries.</li>
<li><strong>Logic</strong>: <code>process_hashes</code>, <code>calculate_estimated_time</code> - Core processing and time estimation logic.</li>
<li><strong>Output</strong>: <code>save_to_json</code>, <code>print_summary_table</code> - Formats and saves results.</li>
</ul>
<hr>
<h2 id="detailed-explanations" class="atx">Detailed Explanations</h2>
<h3 id="configuration-management" class="atx">Configuration Management</h3>
<p>The <code>load_config</code> function reads <code>config.json</code> at startup, parsing it into a Python dictionary. This dictionary is used throughout the tool to access API keys and settings. Unlike earlier versions, there’s no fallback to user prompts—users must ensure the file exists and is correctly formatted.</p>
<ul>
<li><strong>Validation</strong>: The tool checks for the presence of required fields (e.g., <code>misp_url</code> and <code>misp_key</code> for MISP). If a field is missing or empty, the associated service is skipped with a notification.</li>
<li><strong>Flexibility</strong>: The <code>vt_keys</code> field supports a list, allowing multiple VirusTotal keys to be rotated for load balancing.</li>
</ul>
<h3 id="hash-detection" class="atx">Hash Detection</h3>
<p>The <code>detect_hash_type</code> function examines a hash string to determine its type:</p>
<ul>
<li><strong>Logic</strong>: Uses length and a regex check (<code>^[0-9a-fA-F]+$</code>) to validate hexadecimal content.</li>
<li><strong>Supported Types</strong>:<ul>
<li>MD5: 32 characters</li>
<li>SHA1: 40 characters</li>
<li>SHA256: 64 characters</li>
<li>SHA512: 128 characters</li>
</ul>
</li>
<li><strong>Error Handling</strong>: Returns <code>invalid</code> for non-hexadecimal strings or incorrect lengths.</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code class="fenced-code-block language-python">print(detect_hash_type(&quot;0123456789abcdef0123456789abcdef&quot;))  # Output: md5
print(detect_hash_type(&quot;invalid!&quot;))  # Output: invalid</code></pre>
<h3 id="cache-management" class="atx">Cache Management</h3>
<p>The SQLite database (<code>cache.db</code> by default) stores query results to avoid redundant API calls. The schema is simple but effective:</p>
<pre><code class="fenced-code-block language-sql">CREATE TABLE cache (
    hash TEXT,
    hash_type TEXT,
    result TEXT,
    PRIMARY KEY (hash, hash_type)
);</code></pre>
<ul>
<li><strong>check_cache</strong>: Queries the database for existing results, returning them as a parsed JSON object if found.</li>
<li><strong>save_to_cache</strong>: Inserts or updates entries with new results, serialized as JSON strings.</li>
</ul>
<h3 id="service-integrations" class="atx">Service Integrations</h3>
<p>Each service has a dedicated function to handle its API interaction:</p>
<h4 id="misp" class="atx">MISP</h4>
<ul>
<li><strong>Library</strong>: Uses <code>pymisp</code> to connect to the specified <code>misp_url</code> with <code>misp_key</code>.</li>
<li><strong>Query</strong>: Searches for attributes matching the hash, returning a list of matches or an empty result if none are found.</li>
<li><strong>Requirement</strong>: Both <code>misp_url</code> and <code>misp_key</code> must be valid in <code>config.json</code>.</li>
</ul>
<h4 id="circl-hashlookup" class="atx">CIRCL Hashlookup</h4>
<ul>
<li><strong>Endpoint</strong>: Queries <code>https://hashlookup.circl.lu/lookup/&lt;type&gt;/&lt;hash&gt;</code> for MD5, SHA1, or SHA256 hashes.</li>
<li><strong>Authentication</strong>: No API key required, making it accessible by default.</li>
<li><strong>Response</strong>: Returns JSON metadata if the hash is known, or <code>None</code> on a 404 error.</li>
</ul>
<h4 id="otx" class="atx">OTX</h4>
<ul>
<li><strong>API</strong>: Queries AlienVault OTX using the <code>otx_key</code> from <code>config.json</code>.</li>
<li><strong>Rate Limit</strong>: Managed by the <code>otx_worker</code> with a delay to respect the 10,000 requests per hour limit.</li>
<li><strong>Output</strong>: Returns pulse information if the hash is associated with any OTX pulses.</li>
</ul>
<h4 id="kaspersky" class="atx">Kaspersky</h4>
<ul>
<li><strong>API</strong>: Queries Kaspersky OpenTIP using the <code>kaspersky_key</code>.</li>
<li><strong>Response</strong>: Returns the file status (e.g., “malicious”) if not “Clean”; otherwise, indicates no threat.</li>
</ul>
<h4 id="virustotal" class="atx">VirusTotal</h4>
<ul>
<li><strong>API</strong>: Queries VirusTotal using keys from <code>vt_keys</code>, rotating them to manage the 4 requests per minute limit.</li>
<li><strong>Output</strong>: Returns filtered data including <code>last_analysis_stats</code>, <code>tags</code>, and <code>names</code>.</li>
<li><strong>Tor</strong>: Can route requests through Tor if <code>-tor</code> is used in quick mode.</li>
</ul>
<h3 id="multithreading-and-rate-limiting" class="atx">Multithreading and Rate Limiting</h3>
<p>To optimize performance while respecting API limits:</p>
<ul>
<li><strong>OTX Worker</strong>: Processes a queue of hashes with a delay calculated as <code>3600 / 10000</code> seconds per request.</li>
<li><strong>VirusTotal Worker</strong>: Processes a queue with a delay of <code>60 / 4</code> seconds per request.</li>
<li><strong>Implementation</strong>: Both run as daemon threads, started only when their respective services are queried.</li>
</ul>
<h3 id="tor-integration" class="atx">Tor Integration</h3>
<p>The <code>-tor</code> option in quick mode activates Tor for VirusTotal queries:</p>
<ul>
<li><strong>start_tor</strong>: Launches Tor with SOCKS5 (port 9150) and ControlPort (9151) settings, verifying full bootstrapping.</li>
<li><strong>Routing</strong>: The <code>search_virustotal</code> function uses a proxy configuration to route requests through Tor.</li>
<li><strong>Cleanup</strong>: <code>stop_tor</code> ensures Tor shuts down cleanly after use.</li>
</ul>
<h3 id="operational-modes" class="atx">Operational Modes</h3>
<p>The tool supports three modes, each tailored to different analysis needs:</p>
<h4 id="normal-mode" class="atx">Normal Mode</h4>
<ul>
<li><strong>Behavior</strong>: Queries all specified services concurrently, using workers for OTX and VirusTotal.</li>
<li><strong>Use Case</strong>: Ideal for quick, comprehensive scans of hashes against all configured platforms.</li>
</ul>
<h4 id="quick-mode" class="atx">Quick Mode</h4>
<ul>
<li><strong>Behavior</strong>: Sequentially checks the cache, MISP, Hashlookup, OTX, and Kaspersky. If a hash is found, it’s confirmed in VirusTotal (via Tor if <code>-tor</code> is specified).</li>
<li><strong>Use Case</strong>: Best for rapid initial scans with optional anonymity.</li>
</ul>
<h4 id="extra-mode" class="atx">Extra Mode</h4>
<ul>
<li><strong>Behavior</strong>: A phased approach:<ul>
<li><strong>Phase 1</strong>: Queries MISP, Hashlookup, and OTX.</li>
<li><strong>Phase 2</strong>: Prompts the user to query Kaspersky for hashes not found in Phase 1.</li>
<li><strong>Phase 3</strong>: Prompts the user to query VirusTotal for remaining hashes.</li>
<li><strong>Optional</strong>: Uses <code>--vt_confirm</code> to recheck found hashes in VirusTotal.</li>
</ul>
</li>
<li><strong>Use Case</strong>: Suited for thorough, interactive investigations where user control is desired.</li>
</ul>
<p><strong>Example (Extra Mode)</strong>:</p>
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
<ul>
<li><p><strong>JSON Output</strong>: Results are saved to the specified file (default: <code>results.json</code>) in a structured format:</p>
<pre><code class="fenced-code-block language-json">{
    &quot;abc123...&quot;: {&quot;otx&quot;: {&quot;pulse_info&quot;: {&quot;count&quot;: 1}}},
    &quot;def456...&quot;: {}
}</code></pre>
</li>
<li><p><strong>Terminal Summary</strong>: A tabulated view using <code>tabulate</code>:</p>
<pre><code class="fenced-code-block">+----------+------+------------+-----+-----------+------------+
| Hash     | MISP | Hashlookup | OTX | Kaspersky | VirusTotal |
+----------+------+------------+-----+-----------+------------+
| abc123…  | No   | No         | Yes | No        | No         |
| def456…  | No   | No         | No  | No        | No         |
+----------+------+------------+-----+-----------+------------+</code></pre>
</li>
</ul>
<hr>
<h2 id="advanced-topics" class="atx">Advanced Topics</h2>
<h3 id="customization" class="atx">Customization</h3>
<p>To extend the tool with a new service:</p>
<ol>
<li><strong>Define a Query Function</strong>: Create a <code>search_&lt;service&gt;</code> function that interacts with the new service’s API and returns results in a consistent format.</li>
<li><strong>Integrate into Logic</strong>: Update <code>process_hashes</code> to call the new function based on the <code>-service</code> option.</li>
<li><strong>Update CLI</strong>: Add the service name to the <code>-service</code> argument choices in <code>argparse</code>.</li>
</ol>
<h3 id="troubleshooting" class="atx">Troubleshooting</h3>
<ul>
<li><strong>API Errors</strong>: Verify that all keys in <code>config.json</code> are correct and active. Check service documentation for updated endpoints or requirements.</li>
<li><strong>Tor Issues</strong>: Ensure the <code>tor_path</code> is correct and that Tor can connect to the network. Test Tor independently if problems persist.</li>
<li><strong>Rate Limit Problems</strong>: If APIs return rate limit errors, adjust the sleep times in <code>otx_worker</code> and <code>vt_worker</code> to slower intervals.</li>
</ul>
<hr>
<h2 id="conclusion" class="atx">Conclusion</h2>
<p>HybridHashScanner is a versatile, powerful tool for hash analysis, designed with security researchers in mind. Its modular design, caching system, and flexible modes make it adaptable to a wide range of threat intelligence tasks, while Tor integration adds a layer of anonymity for sensitive operations.</p>
<!--EndFragment-->
</body>
</html>