Welcome to the STUDIO wiki!
<h2 data-start="290" data-end="305">Project Name</h2>
<p data-start="306" data-end="409"><strong data-start="306" data-end="350">PROFILE — Quantum Assistant</strong><br data-start="350" data-end="353">
Personal &amp; Business Optimization Platform (Web + Mobile)</p>
<hr data-start="411" data-end="414">
<h2 data-start="416" data-end="437">1. Project Purpose</h2>
<p data-start="439" data-end="519">PROFILE is a dual-mode (Personal / Business) Quantum intelligence assistant designed to:</p>
<ul data-start="520" data-end="745">
<li data-start="520" data-end="583">
<p data-start="522" data-end="583">Collect structured data (psychographic, economic, behavioral)</p>
</li>
<li data-start="584" data-end="648">
<p data-start="586" data-end="648">Visualize insights (health, wealth, relationships, operations)</p>
</li>
<li data-start="649" data-end="680">
<p data-start="651" data-end="680">Run scenarios and predictions</p>
</li>
<li data-start="681" data-end="707">
<p data-start="683" data-end="707">Generate execution plans</p>
</li>
<li data-start="708" data-end="745">
<p data-start="710" data-end="745">Enforce compliance and auditability</p>
</li>
</ul>
<p data-start="747" data-end="799">The system is designed <strong data-start="770" data-end="778">once</strong>, then scales across:</p>
<ul data-start="800" data-end="859">
<li data-start="800" data-end="815">
<p data-start="802" data-end="815">Web (desktop)</p>
</li>
<li data-start="816" data-end="840">
<p data-start="818" data-end="840">Mobile (iOS / Android)</p>
</li>
<li data-start="841" data-end="859">
<p data-start="843" data-end="859">Future AI agents</p>
</li>
</ul>
<hr data-start="861" data-end="864">
<h2 data-start="866" data-end="897">2. Current Status (Snapshot)</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Area | Status
-- | --
UI Design | ✅ Implemented (dark/light, glass UI)
Navigation | ⚠️ Partially wired
Routing Registry | ❌ Missing
Theme Toggle | ⚠️ UI-only (state not global)
Profile Toggle (Personal/Business) | ⚠️ UI-only
Data Models | ⚠️ Demo data incomplete
E2E Tests | ❌ Failing (Playwright, typing)
Wiki Documentation | ❌ Not started

</div></div>
<hr data-start="1279" data-end="1282">
<h2 data-start="1284" data-end="1306">3. Roadmap Overview</h2>
<h3 data-start="1308" data-end="1348">Phase 0 — Foundation (Stabilization)</h3>
<p data-start="1349" data-end="1419"><strong data-start="1349" data-end="1358">Goal:</strong> Make everything clickable, typed, testable, and predictable.</p>
<p data-start="1421" data-end="1437"><strong data-start="1421" data-end="1437">Deliverables</strong></p>
<ul data-start="1438" data-end="1571">
<li data-start="1438" data-end="1462">
<p data-start="1440" data-end="1462">Central Route Registry</p>
</li>
<li data-start="1463" data-end="1488">
<p data-start="1465" data-end="1488">Central Action Registry</p>
</li>
<li data-start="1489" data-end="1524">
<p data-start="1491" data-end="1524">Global Providers (Theme, Profile)</p>
</li>
<li data-start="1525" data-end="1548">
<p data-start="1527" data-end="1548">Fix TypeScript errors</p>
</li>
<li data-start="1549" data-end="1571">
<p data-start="1551" data-end="1571">Fix Playwright setup</p>
</li>
</ul>
<p data-start="1573" data-end="1590"><strong data-start="1573" data-end="1590">Exit Criteria</strong></p>
<ul data-start="1591" data-end="1677">
<li data-start="1591" data-end="1632">
<p data-start="1593" data-end="1632">All buttons navigate or execute actions</p>
</li>
<li data-start="1633" data-end="1649">
<p data-start="1635" data-end="1649">No <code data-start="1638" data-end="1643">any</code> types</p>
</li>
<li data-start="1650" data-end="1677">
<p data-start="1652" data-end="1677">E2E tests compile and run</p>
</li>
</ul>
<hr data-start="1679" data-end="1682">
<h3 data-start="1684" data-end="1723">Phase 1 — Navigation &amp; State Wiring</h3>
<p data-start="1724" data-end="1771"><strong data-start="1724" data-end="1733">Goal:</strong> Ensure UI reflects real system state.</p>
<p data-start="1773" data-end="1786"><strong data-start="1773" data-end="1786">Key Tasks</strong></p>
<ul data-start="1787" data-end="1915">
<li data-start="1787" data-end="1820">
<p data-start="1789" data-end="1820">Wire all menu buttons to routes</p>
</li>
<li data-start="1821" data-end="1855">
<p data-start="1823" data-end="1855">Wire toggles to global providers</p>
</li>
<li data-start="1856" data-end="1896">
<p data-start="1858" data-end="1896">Enforce pointer-events / z-index rules</p>
</li>
<li data-start="1897" data-end="1915">
<p data-start="1899" data-end="1915">Add route guards</p>
</li>
</ul>
<p data-start="1917" data-end="1930"><strong data-start="1917" data-end="1930">Artifacts</strong></p>
<ul data-start="1931" data-end="1997">
<li data-start="1931" data-end="1944">
<p data-start="1933" data-end="1944"><code data-start="1933" data-end="1944">routes.ts</code></p>
</li>
<li data-start="1945" data-end="1959">
<p data-start="1947" data-end="1959"><code data-start="1947" data-end="1959">actions.ts</code></p>
</li>
<li data-start="1960" data-end="1977">
<p data-start="1962" data-end="1977"><code data-start="1962" data-end="1977">ThemeProvider</code></p>
</li>
<li data-start="1978" data-end="1997">
<p data-start="1980" data-end="1997"><code data-start="1980" data-end="1997">ProfileProvider</code></p>
</li>
</ul>
<hr data-start="1999" data-end="2002">
<h3 data-start="2004" data-end="2044">Phase 2 — Profile Intelligence Model</h3>
<p data-start="2045" data-end="2094"><strong data-start="2045" data-end="2054">Goal:</strong> Make profiles meaningful, not cosmetic.</p>
<h4 data-start="2096" data-end="2124">Personal Profile (Demo)</h4>
<ul data-start="2125" data-end="2240">
<li data-start="2125" data-end="2151">
<p data-start="2127" data-end="2151">Identity (DOB, location)</p>
</li>
<li data-start="2152" data-end="2186">
<p data-start="2154" data-end="2186">Psychographics (zodiac → traits)</p>
</li>
<li data-start="2187" data-end="2201">
<p data-start="2189" data-end="2201">Health score</p>
</li>
<li data-start="2202" data-end="2222">
<p data-start="2204" data-end="2222">Relationship score</p>
</li>
<li data-start="2223" data-end="2240">
<p data-start="2225" data-end="2240">Financial score</p>
</li>
</ul>
<h4 data-start="2242" data-end="2270">Business Profile (Demo)</h4>
<ul data-start="2271" data-end="2359">
<li data-start="2271" data-end="2284">
<p data-start="2273" data-end="2284">Entity type</p>
</li>
<li data-start="2285" data-end="2304">
<p data-start="2287" data-end="2304">Compliance status</p>
</li>
<li data-start="2305" data-end="2322">
<p data-start="2307" data-end="2322">Cash flow score</p>
</li>
<li data-start="2323" data-end="2340">
<p data-start="2325" data-end="2340">Risk indicators</p>
</li>
<li data-start="2341" data-end="2359">
<p data-start="2343" data-end="2359">Growth readiness</p>
</li>
</ul>
<p data-start="2361" data-end="2375"><strong data-start="2361" data-end="2375">Indicators</strong></p>
<ul data-start="2376" data-end="2428">
<li data-start="2376" data-end="2393">
<p data-start="2378" data-end="2393">🟢 Good profile</p>
</li>
<li data-start="2394" data-end="2404">
<p data-start="2396" data-end="2404">🟡 Watch</p>
</li>
<li data-start="2405" data-end="2428">
<p data-start="2407" data-end="2428">🔴 Risk / Bad profile</p>
</li>
</ul>
<hr data-start="2430" data-end="2433">
<h3 data-start="2435" data-end="2478">Phase 3 — Data Visualization &amp; Insights</h3>
<p data-start="2479" data-end="2512"><strong data-start="2479" data-end="2488">Goal:</strong> Convert data → insight.</p>
<p data-start="2514" data-end="2528"><strong data-start="2514" data-end="2528">Components</strong></p>
<ul data-start="2529" data-end="2591">
<li data-start="2529" data-end="2540">
<p data-start="2531" data-end="2540">KPI cards</p>
</li>
<li data-start="2541" data-end="2555">
<p data-start="2543" data-end="2555">Trend charts</p>
</li>
<li data-start="2556" data-end="2571">
<p data-start="2558" data-end="2571">Risk heatmaps</p>
</li>
<li data-start="2572" data-end="2591">
<p data-start="2574" data-end="2591">Opportunity flags</p>
</li>
</ul>
<p data-start="2593" data-end="2604"><strong data-start="2593" data-end="2604">Outputs</strong></p>
<ul data-start="2605" data-end="2673">
<li data-start="2605" data-end="2626">
<p data-start="2607" data-end="2626">“What’s going well”</p>
</li>
<li data-start="2627" data-end="2647">
<p data-start="2629" data-end="2647">“What’s degrading”</p>
</li>
<li data-start="2648" data-end="2673">
<p data-start="2650" data-end="2673">“What needs action now”</p>
</li>
</ul>
<hr data-start="2675" data-end="2678">
<h3 data-start="2680" data-end="2721">Phase 4 — Scenario &amp; Execution Engine</h3>
<p data-start="2722" data-end="2759"><strong data-start="2722" data-end="2731">Goal:</strong> Let the system think ahead.</p>
<p data-start="2761" data-end="2773"><strong data-start="2761" data-end="2773">Features</strong></p>
<ul data-start="2774" data-end="2873">
<li data-start="2774" data-end="2820">
<p data-start="2776" data-end="2820">Scenario simulation (best / neutral / worst)</p>
</li>
<li data-start="2821" data-end="2846">
<p data-start="2823" data-end="2846">Decision impact scoring</p>
</li>
<li data-start="2847" data-end="2873">
<p data-start="2849" data-end="2873">Execution plan generator</p>
</li>
</ul>
<p data-start="2875" data-end="2886"><strong data-start="2875" data-end="2886">Example</strong></p>
<blockquote data-start="2887" data-end="2953">
<p data-start="2889" data-end="2953">“If spending continues at this rate, liquidity risk in 42 days.”</p>
</blockquote>
<hr data-start="2955" data-end="2958">
<h3 data-start="2960" data-end="3002">Phase 5 — Automation &amp; Assistant Rules</h3>
<p data-start="3003" data-end="3037"><strong data-start="3003" data-end="3012">Goal:</strong> Reduce manual decisions.</p>
<p data-start="3039" data-end="3050"><strong data-start="3039" data-end="3050">Modules</strong></p>
<ul data-start="3051" data-end="3132">
<li data-start="3051" data-end="3075">
<p data-start="3053" data-end="3075">Assistant Rules Engine</p>
</li>
<li data-start="3076" data-end="3096">
<p data-start="3078" data-end="3096">Approval workflows</p>
</li>
<li data-start="3097" data-end="3112">
<p data-start="3099" data-end="3112">Audit logging</p>
</li>
<li data-start="3113" data-end="3132">
<p data-start="3115" data-end="3132">Override controls</p>
</li>
</ul>
<hr data-start="3134" data-end="3137">
<h3 data-start="3139" data-end="3176">Phase 6 — Compliance &amp; Governance</h3>
<p data-start="3177" data-end="3220"><strong data-start="3177" data-end="3186">Goal:</strong> Make the system enterprise-ready.</p>
<p data-start="3222" data-end="3234"><strong data-start="3222" data-end="3234">Coverage</strong></p>
<ul data-start="3235" data-end="3309">
<li data-start="3235" data-end="3253">
<p data-start="3237" data-end="3253">Privacy controls</p>
</li>
<li data-start="3254" data-end="3273">
<p data-start="3256" data-end="3273">OAuth permissions</p>
</li>
<li data-start="3274" data-end="3288">
<p data-start="3276" data-end="3288">Audit trails</p>
</li>
<li data-start="3289" data-end="3309">
<p data-start="3291" data-end="3309">Jurisdiction flags</p>
</li>
</ul>
<hr data-start="3311" data-end="3314">
<h3 data-start="3316" data-end="3343">Phase 7 — Mobile Parity</h3>
<p data-start="3344" data-end="3388"><strong data-start="3344" data-end="3353">Goal:</strong> Same intelligence, smaller screen.</p>
<p data-start="3390" data-end="3406"><strong data-start="3390" data-end="3406">Deliverables</strong></p>
<ul data-start="3407" data-end="3495">
<li data-start="3407" data-end="3427">
<p data-start="3409" data-end="3427">Shared logic layer</p>
</li>
<li data-start="3428" data-end="3448">
<p data-start="3430" data-end="3448">Responsive layouts</p>
</li>
<li data-start="3449" data-end="3474">
<p data-start="3451" data-end="3474">Mobile-first navigation</p>
</li>
<li data-start="3475" data-end="3495">
<p data-start="3477" data-end="3495">Performance tuning</p>
</li>
</ul>
<hr data-start="3497" data-end="3500">
<h2 data-start="3502" data-end="3528">4. Page-by-Page Roadmap</h2>
<h3 data-start="3530" data-end="3542">Overview</h3>
<ul data-start="3543" data-end="3595">
<li data-start="3543" data-end="3566">
<p data-start="3545" data-end="3566">System health summary</p>
</li>
<li data-start="3567" data-end="3586">
<p data-start="3569" data-end="3586">Global indicators</p>
</li>
<li data-start="3587" data-end="3595">
<p data-start="3589" data-end="3595">Alerts</p>
</li>
</ul>
<h3 data-start="3597" data-end="3620">Profiles &amp; Accounts</h3>
<ul data-start="3621" data-end="3690">
<li data-start="3621" data-end="3649">
<p data-start="3623" data-end="3649">Personal / Business toggle</p>
</li>
<li data-start="3650" data-end="3672">
<p data-start="3652" data-end="3672">Profile completeness</p>
</li>
<li data-start="3673" data-end="3690">
<p data-start="3675" data-end="3690">Risk indicators</p>
</li>
</ul>
<h3 data-start="3692" data-end="3703">Privacy</h3>
<ul data-start="3704" data-end="3740">
<li data-start="3704" data-end="3722">
<p data-start="3706" data-end="3722">Data permissions</p>
</li>
<li data-start="3723" data-end="3740">
<p data-start="3725" data-end="3740">Export / delete</p>
</li>
</ul>
<h3 data-start="3742" data-end="3757">Connections</h3>
<ul data-start="3758" data-end="3796">
<li data-start="3758" data-end="3778">
<p data-start="3760" data-end="3778">OAuth integrations</p>
</li>
<li data-start="3779" data-end="3796">
<p data-start="3781" data-end="3796">Social accounts</p>
</li>
</ul>
<h3 data-start="3798" data-end="3817">Life Management</h3>
<ul data-start="3818" data-end="3881">
<li data-start="3818" data-end="3833">
<p data-start="3820" data-end="3833">Relationships</p>
</li>
<li data-start="3834" data-end="3853">
<p data-start="3836" data-end="3853">Health &amp; wellness</p>
</li>
<li data-start="3854" data-end="3863">
<p data-start="3856" data-end="3863">Finance</p>
</li>
<li data-start="3864" data-end="3881">
<p data-start="3866" data-end="3881">Time &amp; projects</p>
</li>
</ul>
<h3 data-start="3883" data-end="3897">Automation</h3>
<ul data-start="3898" data-end="3939">
<li data-start="3898" data-end="3915">
<p data-start="3900" data-end="3915">Assistant rules</p>
</li>
<li data-start="3916" data-end="3927">
<p data-start="3918" data-end="3927">Approvals</p>
</li>
<li data-start="3928" data-end="3939">
<p data-start="3930" data-end="3939">Audit log</p>
</li>
</ul>
<h3 data-start="3941" data-end="3953">Settings</h3>
<ul data-start="3954" data-end="3978">
<li data-start="3954" data-end="3967">
<p data-start="3956" data-end="3967">Preferences</p>
</li>
<li data-start="3968" data-end="3978">
<p data-start="3970" data-end="3978">Sign out</p>
</li>
</ul>
<hr data-start="3980" data-end="3983">
<h2 data-start="3985" data-end="4007">5. Testing Strategy</h2>
<h3 data-start="4009" data-end="4023">Unit Tests</h3>
<ul data-start="4024" data-end="4060">
<li data-start="4024" data-end="4035">
<p data-start="4026" data-end="4035">Providers</p>
</li>
<li data-start="4036" data-end="4048">
<p data-start="4038" data-end="4048">Registries</p>
</li>
<li data-start="4049" data-end="4060">
<p data-start="4051" data-end="4060">Utilities</p>
</li>
</ul>
<h3 data-start="4062" data-end="4083">Integration Tests</h3>
<ul data-start="4084" data-end="4138">
<li data-start="4084" data-end="4096">
<p data-start="4086" data-end="4096">Navigation</p>
</li>
<li data-start="4097" data-end="4106">
<p data-start="4099" data-end="4106">Toggles</p>
</li>
<li data-start="4107" data-end="4138">
<p data-start="4109" data-end="4138">Data reload on profile switch</p>
</li>
</ul>
<h3 data-start="4140" data-end="4166">E2E Tests (Playwright)</h3>
<ul data-start="4167" data-end="4249">
<li data-start="4167" data-end="4184">
<p data-start="4169" data-end="4184">Menu navigation</p>
</li>
<li data-start="4185" data-end="4199">
<p data-start="4187" data-end="4199">Theme toggle</p>
</li>
<li data-start="4200" data-end="4216">
<p data-start="4202" data-end="4216">Profile toggle</p>
</li>
<li data-start="4217" data-end="4249">
<p data-start="4219" data-end="4249">Good vs bad profile indicators</p>
</li>
</ul>
<hr data-start="4251" data-end="4254">
<h2 data-start="4256" data-end="4285">6. Documentation Standards</h2>
<p data-start="4287" data-end="4313">Every module must include:</p>
<ul data-start="4314" data-end="4373">
<li data-start="4314" data-end="4323">
<p data-start="4316" data-end="4323">Purpose</p>
</li>
<li data-start="4324" data-end="4332">
<p data-start="4326" data-end="4332">Inputs</p>
</li>
<li data-start="4333" data-end="4342">
<p data-start="4335" data-end="4342">Outputs</p>
</li>
<li data-start="4343" data-end="4357">
<p data-start="4345" data-end="4357">Side effects</p>
</li>
<li data-start="4358" data-end="4373">
<p data-start="4360" data-end="4373">Failure modes</p>
</li>
</ul>
<hr data-start="4375" data-end="4378">
<h2 data-start="4380" data-end="4405">7. Deployment Strategy</h2>
<p data-start="4407" data-end="4422"><strong data-start="4407" data-end="4422">Environment</strong></p>
<ul data-start="4423" data-end="4513">
<li data-start="4423" data-end="4448">
<p data-start="4425" data-end="4448">GitHub Codespaces (dev)</p>
</li>
<li data-start="4449" data-end="4476">
<p data-start="4451" data-end="4476">CI (tests + wiring check)</p>
</li>
<li data-start="4477" data-end="4493">
<p data-start="4479" data-end="4493">Preview deploy</p>
</li>
<li data-start="4494" data-end="4513">
<p data-start="4496" data-end="4513">Production deploy</p>
</li>
</ul>
<p data-start="4515" data-end="4529"><strong data-start="4515" data-end="4529">Automation</strong></p>
<ul data-start="4530" data-end="4579">
<li data-start="4530" data-end="4549">
<p data-start="4532" data-end="4549">Wiring auto-check</p>
</li>
<li data-start="4550" data-end="4568">
<p data-start="4552" data-end="4568">Type safety gate</p>
</li>
<li data-start="4569" data-end="4579">
<p data-start="4571" data-end="4579">E2E gate</p>
</li>
</ul>
<hr data-start="4581" data-end="4584">
<h2 data-start="4586" data-end="4610">8. Guiding Principles</h2>
<ul data-start="4612" data-end="4756">
<li data-start="4612" data-end="4633">
<p data-start="4614" data-end="4633">One source of truth</p>
</li>
<li data-start="4634" data-end="4659">
<p data-start="4636" data-end="4659">No visual-only features</p>
</li>
<li data-start="4660" data-end="4680">
<p data-start="4662" data-end="4680">No silent failures</p>
</li>
<li data-start="4681" data-end="4702">
<p data-start="4683" data-end="4702">Everything testable</p>
</li>
<li data-start="4703" data-end="4725">
<p data-start="4705" data-end="4725">Everything auditable</p>
</li>
<li data-start="4726" data-end="4756">
<p data-start="4728" data-end="4756">Design reflects intelligence</p>
</li>
</ul>
<hr data-start="4758" data-end="4761">
<h2 data-start="4763" data-end="4791">9. Next Immediate Actions</h2>
<ol data-start="4793" data-end="4972">
<li data-start="4793" data-end="4824">
<p data-start="4796" data-end="4824">Add Wiki structure in GitHub</p>
</li>
<li data-start="4825" data-end="4856">
<p data-start="4828" data-end="4856">Paste this roadmap as <code data-start="4850" data-end="4856">Home</code></p>
</li>
<li data-start="4857" data-end="4945">
<p data-start="4860" data-end="4876">Create subpages:</p>
<ul data-start="4880" data-end="4945">
<li data-start="4880" data-end="4894">
<p data-start="4882" data-end="4894">Architecture</p>
</li>
<li data-start="4898" data-end="4915">
<p data-start="4900" data-end="4915">Routing &amp; State</p>
</li>
<li data-start="4919" data-end="4932">
<p data-start="4921" data-end="4932">Data Models</p>
</li>
<li data-start="4936" data-end="4945">
<p data-start="4938" data-end="4945">Testing</p>
</li>
</ul>
</li>
<li data-start="4946" data-end="4972">
<p data-start="4949" data-end="4972">Implement Phase 0 tasks</p></li></ol>