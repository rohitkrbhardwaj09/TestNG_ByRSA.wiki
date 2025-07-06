<html><head></head><body><h2>📌 TestNG XML: Using Regular Expressions for <code inline="">include</code> and <code inline="">exclude</code></h2>
<h3>✅ Problem Statement:</h3>
<p>In large test suites (e.g., 100+ test cases), you may be asked to:</p>
<ul>
<li>
<p><strong>Exclude</strong> a specific module's test cases (e.g., <em>Mobile</em>, <em>API</em>)</p>
</li>
<li>
<p>Manually excluding each test is tedious and error-prone.</p>
</li>
</ul>
<hr>
<h2>🧠 Solution: Use <strong>Regular Expressions</strong> in <code inline="">exclude</code> (or <code inline="">include</code>) Tags</h2>
<h3>♻ Naming Convention is Key</h3>
<ul>
<li>
<p>Establish <strong>consistent naming</strong> for test methods.</p>
</li>
<li>
<p>For example, all mobile-related test methods should start with:</p>
<pre><code>mobileLogin()
mobileSignIn()
mobilePay()
</code></pre>
</li>
<li>
<p>Similarly for API, use:</p>
<pre><code>apiLogin(), apiGetData(), etc.
</code></pre>
</li>
</ul>
<hr>
<h3>⚙️ Exclude Using RegEx in TestNG XML</h3>
<pre><code class="language-xml">&lt;methods&gt;
  &lt;exclude name="mobile.*" /&gt;
&lt;/methods&gt;
</code></pre>
<ul>
<li>
<p><code inline="">mobile.*</code> will match all test methods starting with <code inline="">mobile</code></p>
</li>
<li>
<p><code inline="">.*</code> means <em>any character repeated 0 or more times</em></p>
</li>
<li>
<p>Result: All methods starting with "mobile" will be <strong>excluded</strong> from execution</p>
</li>
</ul>
<hr>
<h3>💡 Real-Time Use Case</h3>
<ul>
<li>
<p>Suppose <code inline="">Day3.java</code> contains 100 test methods</p>
</li>
<li>
<p>30 of them belong to the <strong>Mobile</strong> module</p>
</li>
<li>
<p>Instead of excluding 30 methods individually, use:</p>
<pre><code class="language-xml">&lt;exclude name="mobile.*" /&gt;
</code></pre>
</li>
</ul>
<hr>
<h3>🔄 Swapping Modules</h3>
<ul>
<li>
<p>To exclude <strong>API</strong> tests:</p>
<pre><code class="language-xml">&lt;exclude name="api.*" /&gt;
</code></pre>
</li>
</ul>
<hr>
<h2>🥪 Testing Demonstration Summary</h2>
<ol>
<li>
<p>Initially, 7 test cases run.</p>
</li>
<li>
<p>Added 3 mobile tests: <code inline="">mobileSignIn</code>, <code inline="">mobileSignOut</code>, etc.</p>
</li>
<li>
<p>After applying <code inline="">&lt;exclude name="mobile.*" /&gt;</code>:</p>
<ul>
<li>
<p>Total test count still 7</p>
</li>
<li>
<p>The 3 mobile test cases are ignored</p>
</li>
</ul>
</li>
<li>
<p>Changed to <code inline="">&lt;exclude name="api.*" /&gt;</code>:</p>
<ul>
<li>
<p>API test cases now excluded</p>
</li>
<li>
<p>Mobile test cases included again</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>🛆 Running Tests at <strong>Package Level</strong></h2>
<h3>🔍 Why?</h3>
<ul>
<li>
<p>When running <strong>regression tests</strong>, you want to execute <strong>all tests in a package</strong>, regardless of individual class or method.</p>
</li>
</ul>
<h3>✅ Package-Level Test Suite</h3>
<pre><code class="language-xml">&lt;suite name="Test Suite"&gt;
  &lt;test name="Regression Suite"&gt;
    &lt;packages&gt;
      &lt;package name="test" /&gt;
    &lt;/packages&gt;
  &lt;/test&gt;
&lt;/suite&gt;
</code></pre>
<ul>
<li>
<p>Executes all test methods from all classes inside <code inline="">test</code> package.</p>
</li>
<li>
<p>Helps avoid listing each test class individually.</p>
</li>
</ul>
<hr>
<h2>🛠️ Debugging TestNG XML Errors</h2>
<ul>
<li>
<p>Always <strong>read the error log</strong> carefully.</p>
</li>
<li>
<p>Example error:</p>
<pre><code>Line 7, Column 22: Open quote is expected
</code></pre>
<p>➤ Indicates a missing <code inline="">"</code>, easy to miss.</p>
</li>
<li>
<p>Reading logs helps you <strong>learn and debug independently</strong>, rather than relying on forums.</p>
</li>
</ul>
<hr>
<h2>🥪 Use Case Summary</h2>

Scenario | Solution
-- | --
Exclude Mobile tests | <exclude name="mobile.*"/>
Exclude API tests | <exclude name="api.*"/>
Run all in a package | <package name="test"/>


<hr>
<h2>🚀 Real-World Recommendation</h2>
<ul>
<li>
<p>Ensure <strong>naming conventions</strong> in your test methods.</p>
</li>
<li>
<p>Discuss within team to <strong>enforce consistent prefixes</strong> for modules.</p>
</li>
<li>
<p>Greatly simplifies test execution management via TestNG XML.</p>
</li>
</ul>
<hr>
<h2>🔮 Next Topic Preview</h2>
<blockquote>
<p>Upcoming Lecture: <strong>TestNG Annotations</strong></p>
</blockquote>
<ul>
<li>
<p>You'll learn how annotations like <code inline="">@BeforeMethod</code>, <code inline="">@AfterClass</code>, etc. help manage test flow.</p>
</li>
</ul></body></html>