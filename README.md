
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My AI Study Assistant</title>
<style>
body{font-family:Arial;background:#f1f5ff;margin:0;text-align:center;color:#222}
header{background:#5145cd;color:white;padding:25px}
.container{padding:15px;max-width:600px;margin:auto}
button{background:#5145cd;color:white;border:0;padding:13px;margin:7px;border-radius:9px;cursor:pointer}
.card{background:white;padding:18px;margin:12px 0;border-radius:12px;box-shadow:0 2px 8px #ddd}
input{padding:12px;width:80%;border:1px solid #bbb;border-radius:8px}
#result{font-weight:bold;margin:15px}
</style>
</head>
<body>
<header>
<h1>AI Study Assistant</h1>
<p>Your Smart Learning Partner</p>
</header>
<div class="container">
<div class="card">
<h2>AI Study Assistant</h2>
<input id="question" placeholder="Ask your study question">
<button onclick="ask()">Ask</button>
<p id="answer"></p>
</div>
<div class="card">
<h2>Smart Notes</h2>
<button onclick="show('Write short notes and revise daily.')">Open Notes</button>
</div>
<div class="card">
<h2>Important Questions</h2>
<button onclick="show('1. What is Computer? 2. What is RAM? 3. What is Software?')">View Questions</button>
</div>
<div class="card">
<h2>Easy Learning</h2>
<button onclick="show('Learn one topic daily with simple examples.')">Start Learning</button>
</div>
<div class="card">
<h2>Quiz</h2>
<p>What is the brain of a computer?</p>
<button onclick="quiz('CPU')">CPU</button>
<button onclick="quiz('Mouse')">Mouse</button>
<button onclick="quiz('Monitor')">Monitor</button>
<p id="result"></p>
</div>
<div class="card">
<h2>Study Planner</h2>
<button onclick="show('Morning: Revision | Afternoon: Practice | Evening: Study')">View Planner</button>
</div>
<p id="output"></p>
</div>
<script>
function show(message){
document.getElementById("output").innerText=message;
}
function ask(){
let q=document.getElementById("question").value;
document.getElementById("answer").innerText=q ? "Your question: "+q+". Please study this topic and explore it further." : "Please enter a question.";
}
function quiz(a){
document.getElementById("result").innerText=a==="CPU"?"Correct Answer!":"Try Again!";
}
</script>
</body>
</html>
