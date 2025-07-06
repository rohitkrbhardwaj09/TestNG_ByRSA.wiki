# TestNG - Introduction and Installation

## Why TestNG?

TestNG (Test Next Generation) is a powerful testing framework inspired by JUnit and NUnit but introduces new functionalities to make test automation more efficient and flexible.

### Importance in Framework Development:

* TestNG is a key component when building a framework from scratch.
* It provides **complete control over test case execution**.
* Helps in **grouping**, **prioritizing**, and **managing** test cases efficiently.
* Enables **parameterization**, **data-driven testing**, and **dependent test execution**.
* It is often referred to as a **testing framework** because of its wide range of features.

### Key Features:

* Define pre-requisite test cases using dependencies.
* Selectively run specific test groups (e.g., only smoke tests out of 500 total).
* Organize and group test cases easily.
* Execute tests in desired order and configure pre/post conditions.
* Run a test with multiple sets of data via parameterization.
* Integration with external data sources for test inputs.

---

## Installation and Configuration in Eclipse

### Step-by-Step Guide to Install TestNG Plugin:

1. **Open Eclipse**.
2. Navigate to: `Help` > `Eclipse Marketplace`.
3. In the **Find** search box, type `TestNG` and press Enter.
4. Locate **"TestNG for Eclipse"** from the results.
5. Click **Install**.
6. Follow the on-screen instructions: Click **Next** > Accept the agreement > Click **Finish**.
7. Installation will begin (progress will be shown).
8. If prompted with a warning, click **Install Anyway**.
9. Once done, Eclipse will prompt to **restart**. Click **Restart Now**.

### Verifying Installation:

1. Go to: `Window` > `Preferences`.
2. In the **Type Filter Text** box, type `TestNG`.
3. If TestNG appears in the list, the plugin is installed successfully.

> If TestNG is not visible after restarting, the installation may have failed. Repeat the steps to reinstall.

---

## Running Test Cases without Java Compiler (Using TestNG)

### Traditional Java Execution:

* Java programs typically require a `public static void main(String[] args)` method.
* Without this method, Java applications won't compile or run.

### TestNG Approach:

* In TestNG, you **don’t need a main method** to execute tests.
* Test methods are executed using the `@Test` annotation.
* TestNG acts like a test runner that internally uses Java but simplifies test execution.

### Steps to Run a TestNG Test Case:

1. **Create a New Java Project**:

   * Example: `TestNGTutorial`

2. **Create a Package and Class**:

   * Example package: `test`
   * Example class: `ClassOne`

3. **Write a Test Method**:

```java
import org.testng.annotations.Test;

public class ClassOne {

    @Test
    public void demo() {
        System.out.println("hello");
    }
}
```

4. **Add TestNG Library**:

   * Hover over `@Test` annotation.
   * Select **"Add TestNG library to build path"**.
   * Import: `import org.testng.annotations.Test;`

5. **Run the Test**:

   * Right-click the class > `Run As` > `TestNG Test`
   * Output will include:

     * Test result summary
     * Method name and pass/fail status

### Advantages:

* Clean and structured output.
* No need for boilerplate `main` method.
* Enables better integration with automation frameworks.

---

## Multiple Test Cases in a Single Class

### Key Concepts:

* You can define **multiple `@Test` methods** in a single class.
* Each method annotated with `@Test` is treated as a **separate test case**.
* This avoids creating multiple Java classes for separate tests.

### Example:

```java
package com.testngdemo;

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
```

* When executed, both methods will run as independent tests.
* TestNG provides detailed result reporting (e.g., total run, passed, failed).

---

## Day2.java Example (Personal Loan Test):

```java
package com.testngdemo;

import org.testng.annotations.Test;

public class Day2 {

    @Test
    public void Demo3() {
        System.out.println("Good");
    }
}
```

---

## Running Multiple Classes via testng.xml

### Creating a TestNG XML File:

1. **Right-click** on your project > `TestNG` > `Convert to TestNG`.
2. Click **Next** and **Finish**.
3. A file named `testng.xml` will be generated.

### Sample `testng.xml` Structure:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Suite">
  <test thread-count="5" name="Personal Loan">
    <classes>
      <class name="com.testngdemo.Day1"/>
      <class name="com.testngdemo.Day2"/>
      <class name="com.testngdemo.Day4"/>
    </classes>
  </test>
  <test name="Car Loan">
    <classes>
      <class name="com.testngdemo.Day3"/>
    </classes>
  </test>
</suite>
```

### Explanation:

* **Suite**: Top-level tag for the entire test suite.
* **Test**: Represents a module (e.g., Personal Loan, Car Loan).
* **Classes**: List of Java classes to execute.
* **Class**: Each test class with fully qualified name (package + class name).

---

## Day3.java Example (Car Loan Module):

```java
package com.testngdemo;

import org.testng.annotations.Test;

public class Day3 {

    @Test
    public void WebLoginCarLoan() {
        System.out.println("Web Login Car Loan");
    }

    @Test
    public void MobileLoginCarLoan() {
        System.out.println("Mobile Login Car Loan");
    }

    @Test
    public void LoginAPICarLoan() {
        System.out.println("Rest API Car Loan");
    }
}
```

---

## Day4.java Example (Home Loan Module):

```java
package com.testngdemo;

import org.testng.annotations.Test;

public class Day4 {

    @Test
    public void WebLoginHomeLoan() {
        System.out.println("Web Login Home Loan");
    }

    @Test
    public void MobileLoginHomeLoan() {
        System.out.println("Mobile Login Home Loan");
    }

    @Test
    public void LoginAPIHomeLoan() {
        System.out.println("Rest API Home Loan");
    }
}
```

---

## Benefits of Using testng.xml:

* **Modular Control**: Easily define, skip, or focus on specific modules.
* **Scalability**: Handle large-scale test suites with 100s of classes.
* **Maintainability**: Centralized configuration to manage all tests.
* **Flexibility**:

  * Include/exclude entire modules (like Car Loan, Home Loan).
  * Add/remove classes from execution without modifying Java code.
* **Execution Power**: Run entire suite or specific module with one click.

> Example: If the client only wants to run "Car Loan" related tests, simply comment or remove other `<test>` blocks from the XML.

---

**Next Step:** Learn how to **exclude specific test methods** (not just classes) using `@Test(enabled = false)`, `groups`, or `testng.xml` method-level filtering.
