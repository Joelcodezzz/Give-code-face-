I used loeable
These are the prompts i used:
1.Here is my Python program. Build a simple, mobile-friendly web page that does exactly the same thing. Keep every rule, number and condition from my code the same. Don't add new features. 
Ask for three grades. Re-prompt if the input is not a number or is outside

the valid grade range, so invalid values are never included in the average.

scores = []

for course_number in range(1, 4):

    while True:

        try:

            score = float(input(f"Enter the grade for course {course_number}: "))

        except ValueError:

            print("Please enter a number between 0 and 100.")

            continue




        if score < 0 or score > 100:

            print("A grade cannot be below 0 or above 100. Please try again.")

            continue




        scores.append(score)

        break




Assign a letter grade and pass/fail status to each course.

for score in scores:

    if score >= 90:

        grade = "A"

    elif score >= 80:

        grade = "B"

    elif score >= 70:

        grade = "C"

    elif score >= 60:

        grade = "D"

    else:

        grade = "F"




    status = "Pass" if score >= 60 else "Fail"

    print(f"Grade: {grade} - {status}")




Add the grades, then divide by the number of courses to calculate the average.

average = sum(scores) / len(scores)

verdict = "Pass" if average >= 60 else "Fail"




Show the overall result based on the average.

print(f"Average: {average:.2f}")




Show "Excellent!" instead of the pass/fail verdict for averages above 80.

if average > 80:

    print("Excellent!")

else:

    print(f"Overall Verdict: {verdict}")


2.Can you make the output messages If the output is excellent, and if its pass yellowit's not, make red anything beloe that
3.Improve the contrast of the green, yellow, and red messages so they remain easy to read on mobile screens.
