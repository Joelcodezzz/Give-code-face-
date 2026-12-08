# Give-code-face-
computing hw
Joel Oko Djormo Abbeo

## Shareable App Link
- Live URL: https://grade-compass-honours-guide.lovable.app

## Prompts Used (In Order)
1. use htis code to build an app following these steps:Once your Python program works, paste it into a vibe coding platform and ask it to build a web page that does the same thing. Generative AI is explicitly allowed for this part only. Use any platform with a free plan, such as Lovable, Bolt.new, Replit or Claude; check the free limits before you start so you don't run out midway. 1. Start with a clear prompt. You can adapt this one: Here is my Python program. Build a simple, mobile-friendly web page that does exactly the same thing. Keep every rule, number and condition from my code the same. Don't add new features. [paste your code] 2. Improve it in small steps. Ask for one change at a time (colours, layout, a clearer error message), and check it still works after each one. 3. Check it matches your Python. Most platforms rewrite your logic in JavaScript, so the app is not running your Python directly. Run the same five test inputs in Thonny (or any code editor of your choice) and in the app, including a boundary value and a bad input, and record both outputs in your README. If they differ, fix the app with a follow-up prompt, or explain why you couldn't. 4. Save every prompt you send, in order. You will submit them (see What to submit). 5. Get a shareable link to the finished app and take two or three screenshots. this is the code:grade = float(input("What is your grade (0-100)? ")) if grade < 0 or grade > 100: print("Invalid score. Enter a value between 0 and 100.") else: points_short_of_max = round(100.0 - grade, 2) if grade >= 90: letter_grade = "A+" elif grade >= 80: letter_grade = "A" elif grade >= 75: letter_grade = "B+" elif grade >= 70: letter_grade = "B" elif grade >= 60: letter_grade = "C" elif grade >= 50: letter_grade = "D" else: letter_grade = "F" if grade >= 80: standing = "Honours level" elif grade >= 50: standing = "Pass" else: standing = "Resit required" print("Your grade is:", letter_grade, standing, "Points below 100:", points_short_of_max)
2.it should only your grade and and resit required,
nothing else


## Test Results (Python vs. Web App)

### Test 1: `80` (Boundary: A / Honours level)
- **Python output:**
  Your grade is: A (Honours level)
  Points below 100
- **Web app output:** A, Honours level

### Test 2: `74.5` (Normal input: B / Pass)
- **Python output:**
  Your grade is: B (Pass)
  Points below 100
- **Web app output:** B Pass


### Test 3: `49.99` (Boundary: F / Retake)
- **Python output:**
  Your grade is: F (You need to retake the course)
  Points below 100 F resit required
- **Web app output:**


### Test 4: `105` (Out-of-range input)
- **Python output:**
  Invalid score. Enter a value between 0 and 100.
- **Web app output:** Invalid score. Enter a value between 0 and 100

### Test 5: `abc` (Non-numeric bad input)
- **Python output:**
  Invalid input. Please enter a number between 0 and 100.
- **Web app output:**ValueError: could not convert string to float: 'abc'
- **Match / Fix notes:** It has to tell the user to enter a number
