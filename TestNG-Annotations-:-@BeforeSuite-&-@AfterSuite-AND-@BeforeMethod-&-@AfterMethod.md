<html><head></head><body><h2>📊 TestNG Annotations: <code inline="">@BeforeSuite</code>, <code inline="">@AfterSuite</code>, <code inline="">@BeforeMethod</code>, <code inline="">@AfterMethod</code></h2>
<hr>
<h2>🔹 <code inline="">@BeforeSuite</code> &amp; <code inline="">@AfterSuite</code></h2>
<h3>❓ What is a Suite in TestNG?</h3>
<ul>
<li>
<p>In TestNG XML, the <code inline="">&lt;suite&gt;</code> tag wraps <strong>all <code inline="">&lt;test&gt;</code> blocks</strong>.</p>
</li>
<li>
<p>It represents the <strong>entire test suite</strong> (project-level).</p>
</li>
</ul>
<h3>✅ Purpose:</h3>

Annotation | Purpose
-- | --
@BeforeSuite | Runs once before any test classes/methods in the suite.
@AfterSuite | Runs once after all tests in all test folders.


<hr>
<h2>🚀 Summary</h2>
<ul>
<li>
<p><code inline="">@BeforeSuite</code> and <code inline="">@AfterSuite</code> are for <strong>suite-wide setup/teardown</strong></p>
</li>
<li>
<p><code inline="">@BeforeMethod</code> and <code inline="">@AfterMethod</code> are for <strong>per-test-case setup/teardown</strong></p>
</li>
<li>
<p>Choose annotations based on <strong>where you want the control and scope</strong></p>
</li>
</ul>
<hr>
<h2>🔮 Next Topic</h2>
<p>Stay tuned for:</p>
<ul>
<li>
<p><code inline="">@BeforeClass</code> and <code inline="">@AfterClass</code> explanation</p>
</li>
<li>
<p>Final piece of understanding annotation hierarchy</p>
</li>
</ul></body></html>