<html><head></head><body><h2>📊 TestNG Annotations: <code inline="">@BeforeTest</code> and <code inline="">@AfterTest</code></h2>
<h3>✅ Recap</h3>
<p>Previously, we learned:</p>
<ul>
<li>
<p>How to control test case execution using TestNG XML files.</p>
</li>
<li>
<p>Include/Exclude mechanisms for selective execution.</p>
</li>
</ul>
<hr>
<h2>🔍 What are Annotations in TestNG?</h2>
<p>Annotations help control the execution order of methods in TestNG.<br>
Today we explore:</p>
<ul>
<li>
<p><code inline="">@BeforeTest</code></p>
</li>
<li>
<p><code inline="">@AfterTest</code></p>
</li>
</ul>
<hr>
<h2>⚖️ Use Case: Prerequisite Operations</h2>
<p>Imagine this scenario:</p>
<ul>
<li>
<p>You're automating a <strong>Personal Loan</strong> module.</p>
</li>
<li>
<p>You submit loan data, which is reused in next test runs.</p>
</li>
<li>
<p>If data already exists, tests may fail with "data exists" error.</p>
</li>
</ul>
<h3>🔄 Solution:</h3>
<p>Use <code inline="">@BeforeTest</code> to clean or reset the data <strong>before</strong> running any related tests.</p>
<hr>
<h2>🔹 <code inline="">@BeforeTest</code></h2>
<h3>Purpose:</h3>
<p>Executes <strong>once before</strong> any test methods in the <code inline="">&lt;test&gt;</code> block of TestNG XML.</p>
<h3>Usage:</h3>
<p>Place in <strong>any class</strong> part of the test <code inline="">&lt;test&gt;</code> block.</p>
<pre><code class="language-java">@BeforeTest
public void cleanDatabase() {
    System.out.println("Cleaning up database before tests...");
    // Code to clean DB
}
</code></pre>
<h3>Example Use Cases:</h3>
<ul>
<li>
<p>Clean up database records</p>
</li>
<li>
<p>Set base URLs for API tests</p>
</li>
<li>
<p>Start Appium server for mobile tests</p>
</li>
</ul>
<hr>
<h2>🔹 <code inline="">@AfterTest</code></h2>
<h3>Purpose:</h3>
<p>Executes <strong>once after</strong> all test methods in the <code inline="">&lt;test&gt;</code> block.</p>
<h3>Usage:</h3>
<p>Can be placed in any relevant class.</p>
<pre><code class="language-java">@AfterTest
public void teardown() {
    System.out.println("I will execute last");
    // Clean-up actions: cookies, logs, connections
}
</code></pre>
<h3>Example Use Cases:</h3>
<ul>
<li>
<p>Delete cookies (Selenium/Appium)</p>
</li>
<li>
<p>Close API connections</p>
</li>
<li>
<p>Generate reports</p>
</li>
</ul>
<hr>
<h2>📄 XML Test Structure Context</h2>
<pre><code class="language-xml">&lt;suite name="LoanDepartment"&gt;
  &lt;test name="PersonalLoan"&gt;
    &lt;classes&gt;
      &lt;class name="Day1"/&gt;
      &lt;class name="Day2"/&gt;
      &lt;class name="Day4"/&gt;
    &lt;/classes&gt;
  &lt;/test&gt;
  &lt;test name="CarLoan"&gt;
    &lt;classes&gt;
      &lt;class name="Day3"/&gt;
    &lt;/classes&gt;
  &lt;/test&gt;
&lt;/suite&gt;
</code></pre>
<ul>
<li>
<p><code inline="">@BeforeTest</code> and <code inline="">@AfterTest</code> defined in <code inline="">Day1</code>, <code inline="">Day2</code>, or <code inline="">Day4</code> <strong>only apply</strong> to <code inline="">PersonalLoan</code> test folder.</p>
</li>
</ul>
<h3>❌ Misconception:</h3>
<ul>
<li>
<p><code inline="">@AfterTest</code> will NOT run after entire suite unless it's placed in every test folder.</p>
</li>
</ul>
<hr>
<h2>🚫 Common Mistake:</h2>
<h3>Expecting <code inline="">@AfterTest</code> to run after all test cases across modules</h3>
<ul>
<li>
<p>It runs <strong>after all tests inside the same <code inline="">&lt;test&gt;</code> block only</strong>.</p>
</li>
<li>
<p>To run actions <strong>after entire suite</strong>, use <code inline="">@AfterSuite</code> (covered in next lecture).</p>
</li>
</ul>
<hr>
<h2>🚀 Real-World Mapping</h2>

Context | @BeforeTest Use | @AfterTest Use
-- | -- | --
Selenium | Clear data before test run | Delete cookies after test run
API Testing | Set base URI for REST-assured tests | Close connections
Mobile (Appium) | Start Appium server | Stop Appium server


<hr>
<h2>🌟 Key Takeaways</h2>
<ul>
<li>
<p><code inline="">@BeforeTest</code> runs <strong>once before</strong> all test methods in the specified <code inline="">&lt;test&gt;</code> block</p>
</li>
<li>
<p><code inline="">@AfterTest</code> runs <strong>once after</strong> all test methods in the <code inline="">&lt;test&gt;</code> block</p>
</li>
<li>
<p>Scope is limited to individual <code inline="">&lt;test&gt;</code> tag in XML</p>
</li>
<li>
<p>Place cleanup/setup logic in these methods to manage test environments effectively</p>
</li>
</ul>
<hr>
<h2>🔮 Next Up</h2>
<p>We will explore:</p>
<ul>
<li>
<p><code inline="">@BeforeSuite</code></p>
</li>
<li>
<p><code inline="">@AfterSuite</code></p>
</li>
</ul>
<p>To handle setup/teardown tasks across the <strong>entire test suite</strong>.</p>
<p>Stay tuned!</p></body></html>