# Unit Testing Framework

* [Python's 'unittest'- library](https://docs.python.org/3/library/unittest.html)

# Overview

* The unittest library enables developers to create, organize, and execute tests. It provides several essential components, including test cases, test suites, and test runners, making it easy to test individual units of code or entire systems. Its functionality includes setup and teardown methods, assertions, and test discovery.

# Test Fixture

* A test fixture is a setup designed to establish the environment required for a test to run. It ensures that tests run in a consistent and isolated manner by initializing and cleaning up resources before and after each test.

# Test Case

* A test case represents the smallest unit of testing. In unittest, a test case is created by subclassing unittest.TestCase. Each method in the subclass that starts with test is treated as an individual test.

# Test Suit

* A test suite is a collection of test cases or other test suites. It allows developers to group tests logically, enabling the execution of related tests together.

# Test Runner

* A test runner is responsible for executing tests and reporting the results. The most commonly used runner is unittest.TextTestRunner, which outputs results to the console.

# Basic Example 

`import unittest

def add(a, b):
    return a + b

class TestMathOperations(unittest.TestCase):
    def setUp(self):
        print("Setting up the test...")

    def tearDown(self):
        print("Cleaning up after the test...")

    def test_add(self):
        self.assertEqual(add(1, 2), 3)  # Pass
        self.assertNotEqual(add(1, 1), 3)  # Pass

if __name__ == "__main__":
    unittest.main()
`

# Usage

* **Testing Small Units of Code:** Write isolated tests to validate the behavior of functions or classes.

* **Automated Test Execution:** Integrate with CI/CD pipelines to automate test execution for every code change.

* **Organized Test Cases:** Use test suites to group related tests, improving maintainability and readability.

* **Handling Setup and Cleanup:** Employ fixtures to set up and tear down environments automatically for each test.

* **Debugging Failures:** Use assertion methods to pinpoint issues and debug errors.

The unittest library is an indispensable tool for Python developers, providing a robust framework for test-driven development (TDD) and ensuring software reliability. Its intuitive design and flexibility make it a standard choice for unit testing in Python projects.

# Project- test cases

`def get_user_input()`
`def login()`

# Test case- def get_user_input()

`import unittest
from unittest.mock import patch, MagicMock
import streamlit as st

from chatbot import get_user_input

class TestGetUserInput(unittest.TestCase):
    @patch("chatbot.st.text_input")
    @patch("chatbot.st.button")
    @patch("chatbot.voice_interact")
    @patch("chatbot.get_response")
    def test_text_input_trigger(self, mock_get_response, mock_voice_interact, mock_button, mock_text_input):
        # Simulate user typing a question in the text input
        mock_text_input.return_value = "What is AI?"
        mock_button.return_value = False  # Button is not pressed

        get_user_input()

        # Ensure `get_response` is called with the typed question
        mock_get_response.assert_called_once_with("What is AI?")
        mock_voice_interact.assert_not_called()

    @patch("chatbot.st.text_input")
    @patch("chatbot.st.button")
    @patch("chatbot.voice_interact")
    @patch("chatbot.get_response")
    def test_voice_button_trigger(self, mock_get_response, mock_voice_interact, mock_button, mock_text_input):
        # Simulate pressing the voice button
        mock_text_input.return_value = ""
        mock_button.return_value = True  # Button is pressed
        mock_voice_interact.return_value = "Tell me about Python."

        get_user_input()

        # Ensure `get_response` is called with the voice input
        mock_get_response.assert_called_once_with("Tell me about Python.")
        mock_voice_interact.assert_called_once()

if __name__ == "__main__":
    unittest.main()
`

# Test case- def login()

`import unittest
from unittest.mock import patch, MagicMock
import streamlit as st
from page import login  # Replace `page` with the actual module name where the `login` function is defined

class TestLogin(unittest.TestCase):
        @patch("page.st.text_input")
        @patch("page.st.button")
        @patch("page.auth.sign_in_with_email_and_password")
        @patch("page.st.success")
        @patch("page.st.warning")
        @patch("page.subprocess.Popen")
        @patch("page.os._exit")
        def test_successful_login(
        self,
        mock_exit,
        mock_popen,
        mock_warning,
        mock_success,
        mock_sign_in,
        mock_button,
        mock_text_input,
    ):
        # Mock user inputs
        mock_text_input.side_effect = ["showrav5665@gmail.com", "123321"]
        mock_button.return_value = True  # Simulate the login button being pressed
        mock_sign_in.return_value = {"email": "showrav5665@gmail.com"}  # Simulate successful authentication

        # Call the function
        login()

        # Assertions
        mock_sign_in.assert_called_once_with("showrav5665@gmail.com", "123321")
        mock_success.assert_called_once_with("Logged in successfully!")
        mock_popen.assert_called_once()  # Ensure subprocess is invoked
        mock_exit.assert_called_once_with(0)  # Ensure the application exits
        mock_warning.assert_not_called()  # Ensure no warnings are displayed

        @patch("page.st.text_input")
        @patch("page.st.button")
        @patch("page.auth.sign_in_with_email_and_password")
        @patch("page.st.success")
        @patch("page.st.warning")
        @patch("page.subprocess.Popen")
        @patch("page.os._exit")
        def test_failed_login(
            self,
            mock_exit,
            mock_popen,
            mock_warning,
            mock_success,
            mock_sign_in,
            mock_button,
            mock_text_input,
    ):
        # Mock user inputs
        mock_text_input.side_effect = ["showrav5665@gmail.com", "wrongpassword"]
        mock_button.return_value = True  # Simulate the login button being pressed
        mock_sign_in.side_effect = Exception("Login failed")  # Simulate authentication failure

        # Call the function
        login()

        # Assertions
        mock_sign_in.assert_called_once_with("showrav5665@gmail.com", "wrongpassword")
        mock_warning.assert_called_once_with("Incorrect email or Incorrect password!")
        mock_success.assert_not_called()  # Ensure success is not displayed
        mock_popen.assert_not_called()  # Ensure subprocess is not invoked
        mock_exit.assert_not_called()  # Ensure the application does not exit

if __name__ == "__main__":
    unittest.main()
`