# **Test Cases**
Different student submissions have been tested to ensure that the Automated Judge System works correctly for all submissions. The following submissions were used:
* Test Case 1: The system accepts a completely correct submission that fulfills all criteria of the reading rubric. The student receives total marks on their generated PDF report.
* Test Case 2: The system accepts a partially correct submission that follows rules for naming the zipped file, however, the assignment itself is incomplete. The Automated Judge system evaluates the submission and the student receives a lower mark since all grading criteria were not met.
* Test Case 3: The system accepts a zipped file that does not adhere to the naming rules eg. JohnDoe816052917, however, the file is not unzipped (Skipping file JohnDoe816052917 as it does not follow the naming conventions), rendering the student without a report.

# **Test Suite**
The test suite could not be implemented before the project’s submission deadline due to timely constraints, however this is an example of a test suite that implements ExtractionTest:

`package s_jamz;`

`import org.junit.platform.suite.api.SelectClasses;`

`import org.junit.platform.suite.api.Suite;`

`/**`

 `* TestSuite class that aggregates all test classes in the s_jamz package.`

 `* This ensures comprehensive testing of functionalities including file extraction.`

 `*/`

`@Suite`

`@SelectClasses({`

    `ExtractionTest.class,             // Test for file extraction functionalities`

    `PDFGeneratorTest.class            // Test for generating feedback PDFs`

`})`

`public class TestSuite {`

    `// This class serves as a holder for the test classes.`

`}`


# **Demo Video**

https://youtu.be/lH38SiPa3ic?si=BiV3BkhDekU6OczX


# **Contributions**
Developers - Jonathan & Zidane

Testers - Jonathan and Maia

PDF Generation - Saeed

Complete Documentation - April

# **Proof**

[Group 8.pdf](https://github.com/user-attachments/files/17824537/Group.8.pdf)
