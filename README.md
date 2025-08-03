# calculator
<!DOCTYPE html>
<html>
<head>
  <title>Simple Calculator</title>
  <style>
    body {
      font-family: Arial;
      display: flex;
      justify-content: center;
      margin-top: 50px;
    }

    .calculator {
      border: 1px solid #ccc;
      padding: 20px;
      border-radius: 10px;
      width: 220px;
      text-align: center;
      background-color: #f9f9f9;
    }

    input[type="text"] {
      width: 100%;
      height: 40px;
      margin-bottom: 10px;
      font-size: 18px;
      text-align: right;
    }

    .buttons button {
      width: 50px;
      height: 50px;
      margin: 5px;
      font-size: 18px;
      background-color: white;
      border: 1px solid #ccc;
      border-radius: 5px;
      cursor: pointer;
    }

    .buttons .enter {
      background-color: green;
      color: white;
    }
  </style>
</head>
<body>

<div class="calculator">
  <input type="text" id="display" readonly>

  <div class="buttons">
    <button onclick="append('7')">7</button>
    <button onclick="append('8')">8</button>
    <button onclick="append('9')">9</button>
    <button onclick="append('+')">+</button><br>

    <button onclick="append('4')">4</button>
    <button onclick="append('5')">5</button>
    <button onclick="append('6')">6</button>
    <button onclick="append('-')">-</button><br>

    <button onclick="append('1')">1</button>
    <button onclick="append('2')">2</button>
    <button onclick="append('3')">3</button>
    <button onclick="append('')"></button><br>

    <button onclick="append('0')">0</button>
    <button onclick="append('.')">.</button>
    <button onclick="clearDisplay()">C</button>
    <button onclick="append('/')">/</button><br>

    <button class="enter" style="width: 100%;" onclick="calculate()">Enter</button>
  </div>
</div>

<script>
  function append(value) {
    document.getElementById("display").value += value;
  }

  function clearDisplay() {
    document.getElementById("display").value = "";
  }

  function calculate() {
    try {
      let result = eval(document.getElementById("display").value);
      document.getElementById("display").value = result;
    } catch {
      document.getElementById("display").value = "Error";
    }
  }
</script>

</body>
</html>
