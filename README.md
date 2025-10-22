<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Simple Calculator</title>
    <style>
        body {
            background: #f3f3f3;
            font-family: Arial, sans-serif;
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
        }
        .calculator {
            background: #fff;
            padding: 24px 16px 16px 16px;
            border-radius: 12px;
            box-shadow: 0 4px 16px rgba(0,0,0,0.13);
            width: 320px;
        }
        .display {
            width: 100%;
            height: 48px;
            font-size: 2em;
            text-align: right;
            margin-bottom: 18px;
            border: none;
            background: #f9f9f9;
            border-radius: 8px;
            padding: 0 12px;
            box-sizing: border-box;
        }
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }
        button {
            padding: 18px;
            font-size: 1.1em;
            border: none;
            border-radius: 6px;
            background: #eaeaea;
            transition: background 0.2s;
            cursor: pointer;
        }
        button:active {
            background: #d1d1d1;
        }
        .operator {
            background: #ffce6d;
        }
        .equals {
            background: #62d26f;
            color: #fff;
            grid-column: span 2;
        }
        .clear {
            background: #ff6d6d;
            color: #fff;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <input type="text" class="display" id="display" disabled>
        <div class="buttons">
            <button onclick="press('7')">7</button>
            <button onclick="press('8')">8</button>
            <button onclick="press('9')">9</button>
            <button class="operator" onclick="press('/')">÷</button>
            
            <button onclick="press('4')">4</button>
            <button onclick="press('5')">5</button>
            <button onclick="press('6')">6</button>
            <button class="operator" onclick="press('*')">×</button>
            
            <button onclick="press('1')">1</button>
            <button onclick="press('2')">2</button>
            <button onclick="press('3')">3</button>
            <button class="operator" onclick="press('-')">−</button>
            
            <button onclick="press('0')">0</button>
            <button onclick="press('.')">.</button>
            <button class="equals" onclick="calculate()">=</button>
            <button class="operator" onclick="press('+')">+</button>
            
            <button class="clear" onclick="clearDisplay()" style="grid-column: span 4;">C</button>
        </div>
    </div>
    <script>
        let display = document.getElementById('display');
        let currentInput = '';

        function press(char) {
            // Prevent multiple decimals in the same number
            if(char === '.') {
                let tokens = currentInput.split(/[\+\-\*\/]/);
                let lastToken = tokens[tokens.length-1];
                if(lastToken.includes('.')) return;
            }
            currentInput += char;
            display.value = currentInput;
        }

        function calculate() {
            try {
                // Evaluate the string as math expression
                let result = eval(currentInput);
                display.value = result;
                currentInput = result.toString();
            } catch {
                display.value = 'Error';
                currentInput = '';
            }
        }

        function clearDisplay() {
            currentInput = '';
            display.value = '';
        }
    </script>
</body>
</html>
