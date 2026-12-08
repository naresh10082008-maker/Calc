# Ex.06 Design of a Standard Calculator
## Date: 08/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Standard Calculator</title>
    <link rel="stylesheet" href="{% static 'calc_app/style.css' %}">
</head>
<body>
    <div class="calculator">
        <h1>Calculator</h1>

        <div class="display">
            <div id="expression" class="expression"></div>
            <div id="result" class="result">0</div>
        </div>

        <div class="keys">
            <button class="key func" data-action="clear">C</button>
            <button class="key func" data-action="backspace">&#9003;</button>
            <button class="key func" data-action="percent">%</button>
            <button class="key op" data-op="/">&divide;</button>

            <button class="key" data-digit="7">7</button>
            <button class="key" data-digit="8">8</button>
            <button class="key" data-digit="9">9</button>
            <button class="key op" data-op="*">&times;</button>

            <button class="key" data-digit="4">4</button>
            <button class="key" data-digit="5">5</button>
            <button class="key" data-digit="6">6</button>
            <button class="key op" data-op="-">&minus;</button>

            <button class="key" data-digit="1">1</button>
            <button class="key" data-digit="2">2</button>
            <button class="key" data-digit="3">3</button>
            <button class="key op" data-op="+">+</button>

            <button class="key func" data-action="negate">&plusmn;</button>
            <button class="key" data-digit="0">0</button>
            <button class="key" data-action="decimal">.</button>
            <button class="key equals" data-action="equals">=</button>

            <button class="key func wide" data-action="sqrt">&radic;x</button>
            <button class="key op wide" data-op="^">x<sup>y</sup></button>
        </div>

        <p class="hint">Operations: + &nbsp; &minus; &nbsp; &times; &nbsp; &divide; &nbsp; % &nbsp; x<sup>y</sup> &nbsp; &radic;x</p>
    </div>

    <script src="{% static 'calc_app/script.js' %}"></script>
</body>
</html>

## OUTPUT:

<img width="1916" height="1017" alt="Screenshot 2026-12-08 194505" src="https://github.com/user-attachments/assets/1cb17212-0728-4464-92d4-39951932552b" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
