### Goal
Learn about test-driven development.

### Table of Contents
* [State of Android Testing](#State-of-Android-Testing)
* [Unit Tests](#Unit-Tests)
* [Instrumentation Tests](#Instrumentation-Tests)
* [UI Tests](#UI-Tests)
* [End-2-End Tests](#End-2-End-Tests)

# State of Android Testing

Compared to other platforms, Android has had a bit of a reliability problem when it comes to testing.

I'll give you an example.  I was working for this company and we had a ton of tests.  The problem was that our software interacted with other applications in the system, and we wanted to also test that functionality.  We turned to Calabash and Cucumber and re-wrote all of our tests.  Cucumber was great, as the Product Owners were able to understand what the test was meant to do and make corrections. Calabash gave us the power to extend the functionality to do what we needed.  Unfortunately, it relied on _how_ Android worked under the covers.  During a major OS revision (which, you remember happens about once a year) it broke Calabash and all of our tests.  Our ability to run _any_ test was completely broken overnight.

Similarly, at another company, the prior developers jumped on the bandwagon to convert all tests over to Espresso. When I tried to understand why functionality of the application was broken, I realized that the tests were doing things like "Set the text field to XYZ and verify it is XYZ", which didn't validate any of the applications actual business logic.

Google took a look at some of these common problems and came up with a [list of recommendations](https://developer.android.com/training/testing/fundamentals).  The most quoted one has to do with the Testing Pyramid.

To paraphrase, they recommend that _about 70% of your tests are straight Unit Tests, 20% are Integration Tests and 10% UI Tests_.  

Sometimes there is confusion between Integration and Instrumentation.  Sometimes there is confusion between UI Tests and End-2-End Tests.  We'll try to talk about each level of testing and give examples.

Google's document also equates Unit Tests to Small Tests, Integration to Medium Tests and UI Tests to Large Tests.

# Unit Tests

# Instrumentation Tests

# UI Tests

# End-2-End Tests
