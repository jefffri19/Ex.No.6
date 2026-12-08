# Ex.No.6 AI-Assisted Programming and Debugging

# Register no: 212225060104

# Aim: 
Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools


### **2. Tools Required**

1. Python 3.x
2. Google Colab or Jupyter Notebook
3. ChatGPT
4. Google Gemini
5. AI API access (API keys)
6. Python libraries:
   - `requests`
   - `json`
   - `difflib`
   - `os`

### **3. Introduction**

Artificial Intelligence has become an important part of modern software development. AI tools such as ChatGPT and Google Gemini can assist programmers in writing code, identifying errors, debugging programs, explaining complex logic, and suggesting improvements.

AI-assisted programming involves using AI systems to support software development activities. By integrating multiple AI tools through their APIs, programmers can obtain different solutions to the same problem and compare their outputs.

In this experiment, Python is used to interact with multiple AI APIs. The responses are collected, compared, and analyzed to identify differences in correctness, clarity, completeness, and usefulness.

The experiment also demonstrates how automated debugging and output analysis can help developers select better programming solutions.

### **4. Objectives**

1. To understand AI-assisted programming and debugging.
2. To connect Python applications with multiple AI APIs.
3. To send the same programming prompt to different AI tools.
4. To collect and compare AI-generated responses.
5. To identify differences in the generated solutions.
6. To generate actionable insights based on the comparison.
7. To understand the importance of testing and validating AI-generated code.

### **5. Procedure**

1. Install Python and the required libraries.
2. Select two AI tools that provide API access.
3. Obtain the required API keys from the respective providers.
4. Create a Python program to interact with the APIs.
5. Prepare a common programming prompt.
6. Send the prompt to both AI tools.
7. Collect the generated responses.
8. Compare the responses using Python.
9. Identify differences in the generated code and explanations.
10. Generate a summary containing recommendations and actionable insights.
11. Test the generated code and verify its correctness.

## **6. Algorithm**

**Step 1:** Start the Python program.

**Step 2:** Import the required Python libraries.

**Step 3:** Configure the API keys for the selected AI tools.

**Step 4:** Define a common programming prompt.

**Step 5:** Send the prompt to the first AI API.

**Step 6:** Send the same prompt to the second AI API.

**Step 7:** Receive and store both responses.

**Step 8:** Compare the responses using text comparison techniques.

**Step 9:** Analyze the differences in the generated outputs.

**Step 10:** Generate actionable insights based on the comparison.

**Step 11:** Display the results.

**Step 12:** Stop the program.

## **Python Program**

The following program demonstrates how Python can communicate with two AI services using their APIs, compare their responses, and generate a basic analysis.

**Note:** This example uses the OpenAI API and Google Gemini API. You must configure valid API keys and install the required packages before execution.

## **Python Code**

```
import os
import requests
import difflib

# API keys should be stored as environment variables
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")

# Common prompt for both AI tools
prompt = """
Write a Python program to check whether a given number is prime.Explain the logic and include error handling."""

# Function to get response from OpenAI
def get_openai_response(prompt):
        url = "https://api.openai.com/v1/responses"

        headers = {
              "Authorization": f"Bearer {OPENAI_API_KEY}",
              "Content-Type": "application/json"
        }

        data = {
             "model": "gpt-4.1-mini",
             "input": prompt
        }

        response = requests.post(
                  url, headers=headers, json=data, timeout=60
        )
        response.raise_for_status()
        result = response.json()

        texts = []
    for item in result.get("output", []):
        for content in item.get("content", []):
            if content.get("type") == "output_text":
                texts.append(content.get("text", ""))

    return "\n".join(texts)


# Function to get response from Gemini
def get_gemini_response(prompt):
    url = (
        "https://generativelanguage.googleapis.com/v1beta/"
        "models/gemini-2.5-flash:generateContent"
    )

    headers = {
        "x-goog-api-key": GEMINI_API_KEY,
        "Content-Type": "application/json"
    }

    data = {
        "contents": [{
            "parts": [{"text": prompt}]
        }]
    }

    response = requests.post(
        url, headers=headers, json=data, timeout=60
    )
    response.raise_for_status()

    result = response.json()

    return result["candidates"][0]["content"]["parts"][0]["text"]


# Compare two AI responses
def compare_responses(response1, response2):
    similarity = difflib.SequenceMatcher(
        None, response1, response2
    ).ratio()

    print("\nSimilarity Score:",
          round(similarity * 100, 2), "%")

    print("\nDifferences Between Responses:")

    diff = difflib.unified_diff(
        response1.splitlines(),
        response2.splitlines(),
        fromfile="OpenAI",
        tofile="Gemini",
        lineterm=""
    )

    for line in diff:
        print(line)


# Generate actionable insights
def generate_insights(response1, response2):
    print("\nACTIONABLE INSIGHTS")

    if len(response1) > len(response2):
        print("OpenAI generated a longer response.")
    elif len(response2) > len(response1):
        print("Gemini generated a longer response.")
    else:
        print("Both tools generated responses of similar length.")

    print("Review both code solutions for correctness.")
    print("Run test cases to verify the prime number logic.")
    print("Check error handling and edge cases.")
    print("Select the solution that performs correctly.")


# Main program
def main():
    if not OPENAI_API_KEY or not GEMINI_API_KEY:
        print("Please configure both API keys.")
        return

    try:
        print("Getting response from OpenAI...")
        response1 = get_openai_response(prompt)

        print("Getting response from Gemini...")
        response2 = get_gemini_response(prompt)

        print("\n========== OPENAI RESPONSE ==========")
        print(response1)

        print("\n========== GEMINI RESPONSE ==========")
        print(response2)

        compare_responses(response1, response2)

        generate_insights(response1, response2)

    except requests.exceptions.RequestException as error:
        print("API connection error:", error)

    except (KeyError, IndexError, TypeError) as error:
        print("Unexpected API response:", error)


if __name__ == "__main__":
    main()

## **Explanation of the Program**

**1. Importing Libraries**

- `os` is used to access environment variables containing API keys.
- `requests` is used to communicate with AI APIs.
- `difflib` is used to compare the responses generated by different AI tools.

**2. API Integration**

The program connects to two AI services:

- OpenAI API – Generates a Python programming solution.
- Google Gemini API – Generates another solution for the same prompt.

**3. Prompt Submission**

A common prompt is sent to both AI tools to ensure that their responses address the same programming problem.

**4. Response Collection**

The generated responses are received and stored in Python variables.

**5. Output Comparison**

The `SequenceMatcher()` function calculates a textual similarity score between the two responses.

**6. Difference Analysis**

The `unified_diff()` function displays the differences between the generated outputs.

**7. Actionable Insights**

The program provides basic recommendations, such as checking code correctness, testing edge cases, and reviewing error handling.

### **Sample Input**

```
Write a Python program to check whether a given number
is prime. Explain the logic and include error handling.
```

### **Sample Output**

Illustrative output only. Actual responses and similarity scores will depend on the API models and their generated content.

```
Getting response from OpenAI...
Getting response from Gemini...

========== OPENAI RESPONSE ==========

def is_prime(n):
    if not isinstance(n, int) or isinstance(n, bool):
        raise TypeError("Input must be an integer")

    if n <= 1:
        return False

    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False

    return True

========== GEMINI RESPONSE ==========

def check_prime(number):
    if not isinstance(number, int):
        return "Invalid input"

    if number < 2:
        return False

    for i in range(2, number):
        if number % i == 0:
            return False

    return True

Similarity Score: 45.50 %

Differences Between Responses:
- Different function names.
- Different input validation methods.
- Different loop ranges.
- Different error-handling approaches.

ACTIONABLE INSIGHTS

Review both code solutions for correctness.
Run test cases to verify the prime number logic.
Check error handling and edge cases.
Select the solution that performs correctly.
```

### **Comparison of AI Tools**

| Evaluation Criteria | OpenAI                     | Google Gemini              |
| ------------------- | -------------------------- | -------------------------- |
| Code generation     | Generates Python code      | Generates Python code      |
| Explanation         | Provides logic explanation | Provides logic explanation |
| Error handling      | Depends on prompt          | Depends on prompt          |
| Response structure  | Structured output          | Structured output          |
| Code optimization   | Must be evaluated          | Must be evaluated          |
| API integration     | Supported                  | Supported                  |

### **Testing and Debugging**

The generated prime-number program can be tested using the following test cases.

| Input | Expected Output |
| ----- | --------------- |
| 2     | True            |
| 7     | True            |
| 10    | False           |
| 1     | False           |
| 0     | False           |
| -5    | False           |

**Debugging Observations:**

1. Both AI tools can generate solutions for the same programming problem.
2. Different function names and coding approaches may be generated.
3. Input validation is important to prevent unexpected errors.
4. Boundary values such as zero, one, and negative numbers must be tested.
5. AI-generated code should always be executed and verified before implementation.

## **Result Analysis**

The two AI-generated programming solutions are compared using textual similarity and manual code evaluation.

The comparison helps identify:

- Differences in programming logic.
- Differences in code structure.
- Variations in error handling.
- Possible optimization opportunities.
- Improvements required for reliable execution.

A textual similarity score alone cannot determine which solution is better. Correctness, execution time, readability, and test coverage must also be considered.

## **Advantages**

1. Reduces the time required to write initial code.
2. Helps identify programming errors.
3. Provides multiple approaches to solve a problem.
4. Improves understanding of programming concepts.
5. Automates response collection and comparison.
6. Supports faster software development.
7. Helps generate useful debugging suggestions.

## **Limitations**

1. API access may require paid usage or account credits.
2. Internet connectivity is required.
3. AI-generated code may contain logical errors.
4. Different AI tools may produce inconsistent results.
5. API keys must be protected securely.
6. Textual similarity does not measure code correctness.
7. AI recommendations require human verification.

## **Applications**

- Software development and debugging.
- Automated code review.
- Programming education.
- API-based application development.
- Code optimization.
- Software testing.
- Comparing AI-generated algorithms.
- Technical problem-solving.

# **Future Scope**

The proposed system can be improved by adding:

1. Integration with additional AI tools.
2. Automatic execution of generated Python code in a secure environment.
3. Automated unit testing.
4. Detection and classification of programming errors.
5. Performance comparison using execution time and memory usage.
6. AI-based code quality scoring.
7. Automatic generation of debugging reports.

## **Conclusion**

This experiment demonstrated how Python can be integrated with multiple AI tools through APIs to automate programming assistance and debugging activities.

The program sends a common programming prompt to OpenAI and Google Gemini, collects their responses, compares the generated outputs, and produces actionable insights.

The experiment showed that different AI tools may provide different approaches to solving the same programming problem. Comparing their responses helps identify useful coding techniques and possible improvements.

Therefore, AI-assisted programming and debugging can improve software development efficiency when combined with proper testing, validation, and human supervision.

# Result: 
The corresponding Prompt is executed successfully.
