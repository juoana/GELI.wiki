
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Calculadora de Liquidación</title>
  <link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Share Tech Mono', monospace;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background-image: url('https://assets-global.website-files.com/63fe598d630a56279e0cebc9/65ba371c7e8836cf7cce1990_blog_post_account_abstraction_1-p-1080.png');
      background-size: cover;
      background-position: center;
    }

    .container {
      padding: 40px;
      border-radius: 15px;
      width: 90%;
      max-width: 500px;
      text-align: center;
    }

    h1 {
      color: #00ffcc;
      font-size: 32px;
      margin-bottom: 30px;
      text-shadow: 0 0 5px #00ffcc;
    }

    .question {
      font-size: 22px;
      margin-bottom: 22px;
      color: #00ffcc;
    }

    .response-buttons {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .response-buttons button,
    .container button {
      padding: 12px 24px;
      font-size: 18px;
      border: 2px solid #00ffcc;
      border-radius: 10px;
      background: transparent;
      color: #00ffcc;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 0 10px #00ffcc, inset 0 0 5px #00ffcc;
    }

    .response-buttons button:hover,
    .container button:hover {
      background-color: #001f1f;
      transform: scale(1.05);
      box-shadow: 0 0 20px #00ffcc, inset 0 0 10px #00ffcc;
    }

    .result {
      font-size: 22px;
      color: #00ffcc;
      margin-top: 20px;
      display: none;
      text-shadow: 0 0 3px #00ffcc;
    }

    .input-field {
      font-size: 18px;
      padding: 10px;
      margin: 10px 0;
      border-radius: 8px;
      border: 1px solid #00ffcc;
      width: 80%;
      color: #00ffcc;
      background-color: rgba(0, 0, 0, 0.3);
      box-shadow: inset 0 0 8px #00ffcc;
    }

    .robot-img {
      opacity: 0.5;
      border-radius: 200px;
      margin-bottom: 20px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>¡Te puedo ayudar a calcular tu liquidación!</h1>
    <img src="rbt.jpeg" height="410" width="210" class="robot-img" />

    <div id="question-container">
      <p class="question" id="question">¿Tienes algún trabajo?</p>
      <div class="response-buttons">
        <button onclick="nextQuestion(true)">Sí</button>
        <button onclick="nextQuestion(false)">No</button>
      </div>
    </div>

    <div id="result-container" class="result">
      <p id="result-text"></p>
    </div>
  </div>

  <script>
    let questionIndex = 0;
    let responses = [];
    let timeWorking = '';
    let salary = 0;
    let isJustified = null;

    const questions = [
      "¿Tienes algún trabajo?",
      "¿Cuánto tiempo llevas trabajando en la empresa?",
      "¿Cuánto ganas al mes?",
      "¿Te gustaría saber más sobre tu liquidación?",
      "¿El despido fue justificado?"
    ];

    const results = [
      "¡Parece que estás listo para calcular tu liquidación!",
      "¡Parece que aún no tienes trabajo, pero en cualquier momento podrás usar esta herramienta cuando lo necesites!"
    ];

    function nextQuestion(answer) {
      responses.push(answer);
      questionIndex++;

      if (questionIndex === 1 && answer === true) {
        askTimeWorked();
      } else if (questionIndex === 1 && answer === false) {
        showResult(false);
      } else if (questionIndex === 2) {
        askSalary();
      } else if (questionIndex === 3) {
        askJustification();
      } else {
        showNextQuestion();
      }
    }

    function showNextQuestion() {
      document.getElementById("question-container").innerHTML =
        `<p class="question">${questions[questionIndex]}</p>
        <div class="response-buttons">
          <button onclick="nextQuestion(true)">Sí</button>
          <button onclick="nextQuestion(false)">No</button>
        </div>`;
    }

    function askTimeWorked() {
      document.getElementById("question-container").innerHTML =
        `<p class="question">¿Cuánto tiempo llevas trabajando en la empresa?</p>
        <input type="text" id="time-working" class="input-field" placeholder="Ejemplo: 2 años" />
        <br><button onclick="nextQuestionWithTime()">Enviar</button>`;
    }

    function nextQuestionWithTime() {
      timeWorking = document.getElementById('time-working').value;
      questionIndex++;
      askSalary();
    }

    function askSalary() {
      document.getElementById("question-container").innerHTML =
        `<p class="question">¿Cuánto ganas al mes?</p>
        <input type="number" id="salary" class="input-field" placeholder="Ejemplo: 2000" />
        <br><button onclick="nextQuestionWithSalary()">Enviar</button>`;
    }

    function nextQuestionWithSalary() {
      salary = parseFloat(document.getElementById('salary').value);
      questionIndex++;
      askJustification();
    }

    function askJustification() {
      document.getElementById("question-container").innerHTML =
        `<p class="question">¿El despido fue justificado?</p>
        <div class="response-buttons">
          <button onclick="setJustification(true)">Sí</button>
          <button onclick="setJustification(false)">No</button>
        </div>`;
    }

    function setJustification(justified) {
      isJustified = justified;
      calculateLiquidation();
    }

    function calculateLiquidation() {
      let yearsWorked = parseInt(timeWorking.split(" ")[0]);
      if (isNaN(yearsWorked)) yearsWorked = 0;
      if (isNaN(salary)) salary = 0;

      let dailySalary = salary / 30;
      let total = 0;

      if (!isJustified) {
        // Despido injustificado
        let threeMonths = salary * 3;
        let twentyDaysPerYear = dailySalary * 20 * yearsWorked;
        let primaAntiguedad = dailySalary * 12 * yearsWorked;
        total = threeMonths + twentyDaysPerYear + primaAntiguedad;
      } else {
        // Despido justificado
        let primaAntiguedad = dailySalary * 12 * yearsWorked;
        total = primaAntiguedad;
      }

      document.getElementById("result-container").style.display = "block";
      document.getElementById("result-text").textContent =
        `Tu liquidación estimada es de: $${total.toFixed(2)} MXN`;
    }

    function showResult(hasJob) {
      document.getElementById("result-text").textContent = hasJob ? results[0] : results[1];
      document.getElementById("result-container").style.display = "block";
    }
  </script>
</body>
</html>

