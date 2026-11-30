# Reflection – AI Number Program Lab

## GitHub Repo

https://github.com/Adobonator/cmsc115_unit8_lab2

## Iteration 1

### What the AI code does:
- The AI code without knowing what calculation findResult() does, created a template that handles null or empty arrays and compute the sum of values by default.

### Tests passed/failed:
- Tests that failed: testBasicArray(), testEmptyArray(), testNegativeNumbers().
- Test that passed: testSingleValue().

### What surprised you:
- It surprised me that with a very vague prompt, it managed to create a method that it made at least 1 test pass.

### Commit message:
- Iteration 1: AI-generated implementation.

---

## Iteration 2

### What changed:
- Now 3 tests passed: testBasicArray(), testSingleValue(), testNegativeNumbers().
- 1 test failed: testEmptyArray().

### What improved:
- It was able to create an array that worked as well handle negatives values if given as input.

### What still failed and why:
- testEmptyArray() still failed. It created a statement to avoid null or empty arrays, but it failed to work.

### Commit message:
- Iteration 2: largest value implementation.

---

## Iteration 3

### Final behavior:
- All tests passed with no error or issues.

### What was fixed:
- Because the test for testEmptyArray was expecting 'Integer.MIN_VALUE' it failed the first time. Now because the prompt specify it to make it that way the test finally passed.

### What you learned:
- I learned that AI is capable enough to fill in the blanks get a template started for further modification or changes. However, I still need to have an understanding of the underlying code to catch mistakes that the AI generates. Also, if I am to write a prompt, it helps to be as specific as possible to avoid simple mistakes and get a more solid template to work off of.

### Commit message:
- Iteration 3: final version passing all tests.

---

## Final Reflection

- How did AI responses change across prompts?
  - The more specific the prompt was, the better AI was able to get the tests working.
  
- How did testing affect your changes?
  - It makes it easier to focus on the test that failed and only make changes to those who failed.
  
- What did version control help you understand?
  - It helped me understand the importance of being organized and track changes through the lif of the code.
