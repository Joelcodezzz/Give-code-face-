Joel Oko Djormo Abbeo, Cohort D,Brief 1(Grade checker)
Copy and paste this code to run:
# Store each valid grade here so we can calculate the average after all three
# courses have been entered.
scores = []

# Ask for grades for courses 1, 2, and 3.
for course_number in range(1, 4):
    # Keep asking for this course's grade until the user enters a valid one.
    while True:
        try:
            # input() gives text, so float() converts it to a number for checking
            # and calculations. It also lets grades include decimal points.
            score = float(input(f"Enter the grade for course {course_number}: "))
        except ValueError:
            # The response was not a number. Show how to fix it and ask again.
            print("Please enter a number between 0 and 100.")
            continue

        # Grades below 0 or above 100 are not valid, so ask again.
        if score < 0 or score > 100:
            print("A grade cannot be below 0 or above 100. Please try again.")
            continue

        # Save the grade only after it passes both input checks.
        scores.append(score)
        # This grade is valid, so move on to the next course.
        break

# Check each saved grade against the grade bands, from highest to lowest.
for score in scores:
    if score >= 90:
        grade = "A"
        description = "Remarkable"
    elif score >= 80:
        grade = "B"
        description = "Very good"
    elif score >= 70:
        grade = "C"
        description = "Good"
    elif score >= 60:
        grade = "D"
        description = "Pass"
    else:
        grade = "F"
        description = "Fail"

    print(f"Grade: {grade} - {description}")

# Add all three grades and divide by how many grades were entered.
average = sum(scores) / len(scores)

# Show the average, then choose feedback for its range. Checking from highest to
# lowest makes each later range stop below the previous range's lower limit.
print(f"Average: {average:.2f}")
if average >= 90:
    print("Excellent!")
elif average >= 80:
    print("Keep it up!")
elif average >= 70:
    print("Well done!")
elif average >= 60:
    print("You can do better.")
elif average >= 50:
    print("Better luck next time.")
else:
    print("Come and see me.")


This is the link to the live app: https://pocket-py-playground.lovable.app
