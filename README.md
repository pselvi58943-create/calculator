# Ex.No:06 JavaScript Calculator
## Date:14/11/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
<title>Calculator</title>
<style>
body { display: flex; justify-content: center; align-items: center; height: 100vh; background: #f0f0f0; font-family: Arial; }
.calc { background: black; padding: 20px; border-radius: 20px; width: 280px; }
#display { width: 100%; height: 60px; font-size: 30px; text-align: right; border: none; border-radius: 10px; margin-bottom: 15px; padding: 5px; }
.buttons { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
button { height: 60px; font-size: 22px; border: none; border-radius: 50%; cursor: pointer; background: #333; color: white; }
button.orange { background: orange; }
button.grey { background: #a5a5a5; color: black; }
button.zero { grid-column: span 2; border-radius: 30px; }
</style>
</head>
<body>
<div class="calc">
<input type="text" id="display" readonly>
<div class="buttons">
<button class="grey" onclick="clearAll()">AC</button>
<button class="grey" onclick="del()">DEL</button>
<button class="grey" onclick="add('%')">%</button>
<button class="orange" onclick="add('/')">/</button>
<button onclick="add('7')">7</button>
<button onclick="add('8')">8</button>
<button onclick="add('9')">9</button>
<button class="orange" onclick="add('*')">x</button>
<button onclick="add('4')">4</button>
<button onclick="add('5')">5</button>
<button onclick="add('6')">6</button>
<button class="orange" onclick="add('-')">-</button>
<button onclick="add('1')">1</button>
<button onclick="add('2')">2</button>
<button onclick="add('3')">3</button>
<button class="orange" onclick="add('+')">+</button>
<button class="zero" onclick="add('0')">0</button>
<button onclick="add('.')">.</button>
<button class="orange" onclick="calc()">=</button>
</div>
</div>
<script>
let d = document.getElementById("display");
function add(v){ d.value += v; }
function clearAll(){ d.value = ""; }
function del(){ d.value = d.value.slice(0,-1); }
function calc(){
  try{ d.value = eval(d.value); }
  catch(e){ d.value = "Error"; }
}
</script>
</body>
</html>
```



## OUTPUT

<img width="1257" height="710" alt="Screenshot 2026-12-06 144938" src="https://github.com/user-attachments/assets/fa4007c9-9de5-4778-8bcc-07ceba786cb7" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


