<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Excel Foundations Interactive Review</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height: 1.6; background-color: #f4f7f6; color: #333; display: flex; justify-content: center; padding: 20px; }
        .container { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); max-width: 600px; width: 100%; }
        h1 { color: #217346; border-bottom: 2px solid #217346; padding-bottom: 10px; }
        .question { margin-bottom: 20px; padding: 15px; border: 1px solid #e1e1e1; border-radius: 5px; }
        .options { list-style: none; padding: 0; }
        .options li { margin: 10px 0; }
        button { background-color: #217346; color: white; border: none; padding: 10px 20px; border-radius: 4px; cursor: pointer; font-size: 16px; }
        button:hover { background-color: #1a5a37; }
        .feedback { margin-top: 10px; font-weight: bold; display: none; }
        .correct { color: #217346; }
        .incorrect { color: #d93025; }
    </style>
</head>
<body>

<div class="container">
    <h1>Excel Basics Check-In</h1>
    <p>Test your knowledge on this week's foundational concepts!</p>

    <div class="question">
        <p>1. How would you write the cell range for a block starting at <strong>A10</strong> and ending at <strong>D15</strong>?</p>
        <input type="text" id="q1" placeholder="Type answer here...">
        <button onclick="checkTextAnswer('q1', 'A10:D15', 'feedback1')">Check Answer</button>
        <div id="feedback1" class="feedback"></div>
    </div>

    <div class="question">
        <p>2. You see <strong>#####</strong> in a cell. What is the problem?</p>
        <ul class="options">
            <li><input type="radio" name="q2" value="wrong"> The formula has a typo.</li>
            <li><input type="radio" name="q2" value="correct"> The column is too narrow.</li>
            <li><input type="radio" name="q2" value="wrong"> The file is corrupted.</li>
        </ul>
        <button onclick="checkRadioAnswer('q2', 'feedback2')">Check Answer</button>
        <div id="feedback2" class="feedback"></div>
    </div>

    <div class="question">
        <p>3. Every Excel formula or function must begin with which symbol?</p>
        <input type="text" id="q3" style="width: 40px;" maxlength="1">
        <button onclick="checkTextAnswer('q3', '=', 'feedback3')">Check Answer</button>
        <div id="feedback3" class="feedback"></div>
    </div>

    <div class="question">
        <p>4. Which function would you use to find the highest value in a range?</p>
        <ul class="options">
            <li><input type="radio" name="q4" value="wrong"> SUM</li>
            <li><input type="radio" name="q4" value="correct"> MAX</li>
            <li><input type="radio" name="q4" value="wrong"> AVERAGE</li>
        </ul>
        <button onclick="checkRadioAnswer('q4', 'feedback4')">Check Answer</button>
        <div id="feedback4" class="feedback"></div>
    </div>
</div>

<script>
    function checkTextAnswer(inputId, correctVal, feedbackId) {
        const input = document.getElementById(inputId).value.trim().toUpperCase();
        const feedback = document.getElementById(feedbackId);
        feedback.style.display = "block";
        if (input === correctVal.toUpperCase()) {
            feedback.innerHTML = "Correct!";
            feedback.className = "feedback correct";
        } else {
            feedback.innerHTML = "Not quite. Try again!";
            feedback.className = "feedback incorrect";
        }
    }

    function checkRadioAnswer(name, feedbackId) {
        const options = document.getElementsByName(name);
        const feedback = document.getElementById(feedbackId);
        feedback.style.display = "block";
        let selectedValue = "";
        for (const option of options) {
            if (option.checked) {
                selectedValue = option.value;
                break;
            }
        }
        if (selectedValue === "correct") {
            feedback.innerHTML = "Correct!";
            feedback.className = "feedback correct";
        } else {
            feedback.innerHTML = "Try again!";
            feedback.className = "feedback incorrect";
        }
    }
</script>

</body>
</html>
