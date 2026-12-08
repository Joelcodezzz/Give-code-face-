START
    CREATE empty list scores
    FOR course_number FROM 1 TO 3 DO
        SET valid_input TO FALSE
        WHILE valid_input IS FALSE DO
            PROMPT "Enter the grade for course " + course_number
            READ user_input
            IF user_input is NOT a valid number THEN
                OUTPUT "Please enter a number between 0 and 100."
            ELSE
                CONVERT user_input to decimal number score
                IF score < 0 OR score > 100 THEN
                    OUTPUT "A grade cannot be below 0 or above 100. Please try again."
                ELSE
                    ADD score TO scores
                    SET valid_input TO TRUE
                END IF
            END IF
        END WHILE
    END FOR
    FOR EACH score IN scores DO
        IF score >= 90 THEN
            SET grade TO "A"
            SET description TO "Remarkable"
        ELSE IF score >= 80 THEN
            SET grade TO "B"
            SET description TO "Very good"
        ELSE IF score >= 70 THEN
            SET grade TO "C"
            SET description TO "Good"
        ELSE IF score >= 60 THEN
            SET grade TO "D"
            SET description TO "Pass"
        ELSE
            SET grade TO "F"
            SET description TO "Fail"
        END IF
        OUTPUT "Grade: " + grade + " - " + description
    END FOR
    CALCULATE average = SUM(scores) / LENGTH(scores)
    OUTPUT "Average: " + average formatted to 2 decimal places
    IF average >= 90 THEN
        OUTPUT "Excellent!"
    ELSE IF average >= 80 THEN
        OUTPUT "Keep it up!"
    ELSE IF average >= 70 THEN
        OUTPUT "Well done!"
    ELSE IF average >= 60 THEN
        OUTPUT "You can do better."
    ELSE IF average >= 50 THEN
        OUTPUT "Better luck next time."
    ELSE
        OUTPUT "Come and see me."
    END IF
END
   
