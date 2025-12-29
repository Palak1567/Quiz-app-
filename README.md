# Quiz-app-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz App</title>
<style>
body { font-family: Arial; background: #f0f2f5; display: flex; justify-content: center; align-items: center; height: 100vh; }
.quiz-container { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.2); width: 350px; text-align: center; }
h2 { color: #4CAF50; }
ul { list-style: none; padding: 0; margin-top: 20px; }
li { margin: 10px 0; }
button { width: 100%; padding: 10px; background: #4CAF50; color: white; border: none; border-radius: 5px; cursor: pointer; }
button:hover { background: #45a049; }
#score { margin-top: 20px; font-weight: bold; }
input { padding: 8px; width: 80%; margin-bottom: 15px; border-radius: 5px; border: 1px solid #ccc; }
</style>
</head>
<body>

<div class="quiz-container" id="quizBox">
<h2>Enter your name to start the quiz:</h2>
<input type="text" id="username" placeholder="Your Name">
<button id="startBtn">Start Quiz</button>

<ul id="quizArea" style="display:none;">
<li><button id="btn0">Option 1</button></li>
<li><button id="btn1">Option 2</button></li>
<li><button id="btn2">Option 3</button></li>
<li><button id="btn3">Option 4</button></li>
</ul>
<p id="score"></p>
</div>

<script>
const quiz = [
  {q:"What does HTML stand for?", options:["Hyper Text Markup Language","Home Tool Markup Language","Hyperlinks and Text Markup Language","Hyper Tool Markup Language"], a:0},
  {q:"Which language runs in the browser?", options:["Java","C++","JavaScript","Python"], a:2},
  {q:"Which tag is used to include JavaScript in HTML?", options:["<js>","<javascript>","<script>","<code>"], a:2}
];

let current = 0;
let score = 0;
let username = "";

const quizBox = document.getElementById("quizBox");
const quizArea = document.getElementById("quizArea");
const startBtn = document.getElementById("startBtn");
const nameInput = document.getElementById("username");
const questionEl = document.createElement("h2");
quizBox.insertBefore(questionEl, quizArea);

const btns = [document.getElementById("btn0"), document.getElementById("btn1"), document.getElementById("btn2"), document.getElementById("btn3")];
const scoreEl = document.getElementById("score");

// Start quiz button
startBtn.onclick = ()=>{
  username = nameInput.value.trim();
  if(username === "") {
    alert("Please enter your name to start!");
    return;
  }
  nameInput.style.display = "none";
  startBtn.style.display = "none";
  quizArea.style.display = "block";
  showQuestion();
}

function showQuestion() {
  if(current >= quiz.length) {
    questionEl.textContent = "Quiz Completed!";
    quizArea.style.display = "none";
    scoreEl.textContent = username + ", your score is: " + score + "/" + quiz.length;
    return;
  }
  let q = quiz[current];
  questionEl.textContent = q.q;
  btns.forEach((btn,i)=>{
    btn.textContent = q.options[i];
    btn.onclick = ()=>{
      if(i === q.a) score++;
      current++;
      showQuestion();
    }
  });
}
</script>

</body>
</html>