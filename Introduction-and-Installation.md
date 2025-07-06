<html><head></head><body><h1>TestNG - Introduction and Installation</h1>
<h2>Why TestNG?</h2>
<p>TestNG (Test Next Generation) is a powerful testing framework inspired by JUnit and NUnit but introduces new functionalities to make test automation more efficient and flexible.</p>
<h3>Importance in Framework Development:</h3>
<ul>
<li>
<p>TestNG is a key component when building a framework from scratch.</p>
</li>
<li>
<p>It provides <strong>complete control over test case execution</strong>.</p>
</li>
<li>
<p>Helps in <strong>grouping</strong>, <strong>prioritizing</strong>, and <strong>managing</strong> test cases efficiently.</p>
</li>
<li>
<p>Enables <strong>parameterization</strong>, <strong>data-driven testing</strong>, and <strong>dependent test execution</strong>.</p>
</li>
<li>
<p>It is often referred to as a <strong>testing framework</strong> because of its wide range of features.</p>
</li>
</ul>
<h3>Key Features:</h3>
<ul>
<li>
<p>Define pre-requisite test cases using dependencies.</p>
</li>
<li>
<p>Selectively run specific test groups (e.g., only smoke tests out of 500 total).</p>
</li>
<li>
<p>Organize and group test cases easily.</p>
</li>
<li>
<p>Execute tests in desired order and configure pre/post conditions.</p>
</li>
<li>
<p>Run a test with multiple sets of data via parameterization.</p>
</li>
<li>
<p>Integration with external data sources for test inputs.</p>
</li>
</ul>
<hr>
<h2>Installation and Configuration in Eclipse</h2>
<h3>Step-by-Step Guide to Install TestNG Plugin:</h3>
<ol>
<li>
<p><strong>Open Eclipse</strong>.</p>
</li>
<li>
<p>Navigate to: <code inline="">Help</code> &gt; <code inline="">Eclipse Marketplace</code>.</p>
</li>
<li>
<p>In the <strong>Find</strong> search box, type <code inline="">TestNG</code> and press Enter.</p>
</li>
<li>
<p>Locate <strong>"TestNG for Eclipse"</strong> from the results.</p>
</li>
<li>
<p>Click <strong>Install</strong>.</p>
</li>
<li>
<p>Follow the on-screen instructions: Click <strong>Next</strong> &gt; Accept the agreement &gt; Click <strong>Finish</strong>.</p>
</li>
<li>
<p>Installation will begin (progress will be shown).</p>
</li>
<li>
<p>If prompted with a warning, click <strong>Install Anyway</strong>.</p>
</li>
<li>
<p>Once done, Eclipse will prompt to <strong>restart</strong>. Click <strong>Restart Now</strong>.</p>
</li>
</ol>
<h3>Verifying Installation:</h3>
<ol>
<li>
<p>Go to: <code inline="">Window</code> &gt; <code inline="">Preferences</code>.</p>
</li>
<li>
<p>In the <strong>Type Filter Text</strong> box, type <code inline="">TestNG</code>.</p>
</li>
<li>
<p>If TestNG appears in the list, the plugin is installed successfully.</p>
</li>
</ol>
<blockquote>
<p>If TestNG is not visible after restarting, the installation may have failed. Repeat the steps to reinstall.</p>
</blockquote>
<hr>
<h2>Running Test Cases without Java Compiler (Using TestNG)</h2>
<h3>Traditional Java Execution:</h3>
<ul>
<li>
<p>Java programs typically require a <code inline="">public static void main(String[] args)</code> method.</p>
</li>
<li>
<p>Without this method, Java applications won't compile or run.</p>
</li>
</ul>
<h3>TestNG Approach:</h3>
<ul>
<li>
<p>In TestNG, you <strong>don’t need a main method</strong> to execute tests.</p>
</li>
<li>
<p>Test methods are executed using the <code inline="">@Test</code> annotation.</p>
</li>
<li>
<p>TestNG acts like a test runner that internally uses Java but simplifies test execution.</p>
</li>
</ul>
<h3>Steps to Run a TestNG Test Case:</h3>
<ol>
<li>
<p><strong>Create a New Java Project</strong>:</p>
<ul>
<li>
<p>Example: <code inline="">TestNGTutorial</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Create a Package and Class</strong>:</p>
<ul>
<li>
<p>Example package: <code inline="">test</code></p>
</li>
<li>
<p>Example class: <code inline="">ClassOne</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Write a Test Method</strong>:</p>
</li>
</ol>
<pre><code class="language-java">import org.testng.annotations.Test;

public class ClassOne {

    @Test
    public void demo() {
        System.out.println("hello");
    }
}
</code></pre>
<ol start="4">
<li>
<p><strong>Add TestNG Library</strong>:</p>
<ul>
<li>
<p>Hover over <code inline="">@Test</code> annotation.</p>
</li>
<li>
<p>Select <strong>"Add TestNG library to build path"</strong>.</p>
</li>
<li>
<p>Import: <code inline="">import org.testng.annotations.Test;</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Run the Test</strong>:</p>
<ul>
<li>
<p>Right-click the class &gt; <code inline="">Run As</code> &gt; <code inline="">TestNG Test</code></p>
</li>
<li>
<p>Output will include:</p>
<ul>
<li>
<p>Test result summary</p>
</li>
<li>
<p>Method name and pass/fail status</p>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<h3>Advantages:</h3>
<ul>
<li>
<p>Clean and structured output.</p>
</li>
<li>
<p>No need for boilerplate <code inline="">main</code> method.</p>
</li>
<li>
<p>Enables better integration with automation frameworks.</p>
</li>
</ul>
<hr>
<h2>Multiple Test Cases in a Single Class</h2>
<h3>Key Concepts:</h3>
<ul>
<li>
<p>You can define <strong>multiple <code inline="">@Test</code> methods</strong> in a single class.</p>
</li>
<li>
<p>Each method annotated with <code inline="">@Test</code> is treated as a <strong>separate test case</strong>.</p>
</li>
<li>
<p>This avoids creating multiple Java classes for separate tests.</p>
</li>
</ul>
<h3>Example (Day1.java - Personal Loan Module):</h3>
<pre><code class="language-java">package com.testngdemo;

import org.testng.annotations.Test;

public class Day1 {

    @Test
    public void Demo() {
        System.out.println("Hello");
    }

    @Test
    public void Demo2() {
        System.out.println("Bye");
    }
}
</code></pre>
<hr>
<h2>Day2.java Example (Personal Loan Test):</h2>
<pre><code class="language-java">package com.testngdemo;

import org.testng.annotations.Test;

public class Day2 {

    @Test
    public void Demo3() {
        System.out.println("Good");
    }
}
</code></pre>
<hr>
<h2>Day3.java Example (Car Loan Module):</h2>
<pre><code class="language-java">package com.testngdemo;

import org.testng.annotations.Test;

public class Day3 {

    @Test
    public void WebLoginCarLoan() {
        // selenium
        System.out.println("Web Login Car Loan");
    }

    @Test
    public void MobileLoginCarLoan() {
        // appium
        System.out.println("Mobile Login Car Loan");
    }

    @Test
    public void LoginAPICarLoan() {
        // Rest API
        System.out.println("Rest API Car Loan");
    }
}
</code></pre>
<hr>
<h2>Day4.java Example (Home Loan Module):</h2>
<pre><code class="language-java">package com.testngdemo;

import org.testng.annotations.Test;

public class Day4 {

    @Test
    public void WebLoginHomeLoan() {
        // selenium
        System.out.println("Web Login Home Loan");
    }

    @Test
    public void MobileLoginHomeLoan() {
        // appium
        System.out.println("Mobile Login Home Loan");
    }

    @Test
    public void LoginAPIHomeLoan() {
        // Rest API
        System.out.println("Rest API Home Loan");
    }
}
</code></pre>
<hr>
<h2>testng.xml (Include &amp; Exclude Methods by Scenario)</h2>
<pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd"&gt;
&lt;suite name="Suite"&gt;

  &lt;!-- Scenario: Run Personal Loan module but exclude 'Demo2' from Day1 and run only 'LoginAPIHomeLoan' in Day4 --&gt;
  &lt;test thread-count="5" name="Personal Loan"&gt;
    &lt;classes&gt;
      &lt;class name="com.testngdemo.Day1"&gt;
        &lt;methods&gt;
          &lt;exclude name="Demo2"/&gt;
        &lt;/methods&gt;
      &lt;/class&gt;
      &lt;class name="com.testngdemo.Day2"/&gt;
      &lt;class name="com.testngdemo.Day4"&gt;
        &lt;methods&gt;
          &lt;include name="LoginAPIHomeLoan"/&gt;
        &lt;/methods&gt;
      &lt;/class&gt;
    &lt;/classes&gt;
  &lt;/test&gt;

  &lt;!-- Scenario: Run Car Loan module but exclude 'MobileLoginCarLoan' from execution --&gt;
  &lt;test name="Car Loan"&gt;
    &lt;classes&gt;
      &lt;class name="com.testngdemo.Day3"&gt;
        &lt;methods&gt;
          &lt;exclude name="MobileLoginCarLoan"/&gt;
        &lt;/methods&gt;
      &lt;/class&gt;
    &lt;/classes&gt;
  &lt;/test&gt;

&lt;/suite&gt;
</code></pre>
<hr>
<h2>Benefits of Using Include/Exclude Mechanism</h2>
<h3>Use Cases &amp; Their Solutions:</h3>

Scenario | Objective | XML Strategy
-- | -- | --
Exclude a test method | Client doesn't want "MobileLoginCarLoan" | Use <exclude> inside <methods> tag
Include only one method | Client wants only "LoginAPIHomeLoan" to run | Use <include> tag, skip others
Skip 98 of 100 tests | Avoid listing 98 excludes | Use <include> for required 2 only


<h3>Best Practices:</h3>
<ul>
<li>
<p>Use <code inline="">&lt;exclude&gt;</code> for 1–2 exclusions.</p>
</li>
<li>
<p>Use <code inline="">&lt;include&gt;</code> when most tests need to be skipped.</p>
</li>
<li>
<p>Avoid cluttering XML with redundant includes/excludes.</p>
</li>
<li>
<p>Create separate XMLs for different test suites (modules).</p>
</li>
</ul>
<hr>
<p><strong>Next Step:</strong> Learn how to <strong>group tests</strong> using <code inline="">@Test(groups=...)</code> and control execution using XML-defined groups.</p></body></html>