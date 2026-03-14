<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>اختبار الإدمان على الألعاب والمخدرات الرقمية</title>

<style>

body{
font-family:Arial;
background:linear-gradient(135deg,#5f9cff,#8f5eff);
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
margin:0;
}

.container{
background:white;
padding:30px;
border-radius:15px;
width:90%;
max-width:700px;
box-shadow:0 10px 25px rgba(0,0,0,0.25);
text-align:center;
}

h1{
margin-bottom:10px;
}

.progress{
height:10px;
background:#eee;
border-radius:10px;
overflow:hidden;
margin-bottom:20px;
}

.progress-bar{
height:10px;
background:#5f9cff;
width:0%;
transition:0.4s;
}

.answers button{
display:block;
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:8px;
background:#f2f2f2;
cursor:pointer;
font-size:16px;
transition:0.2s;
}

.answers button:hover{
background:#e0e7ff;
}

.result{
display:none;
margin-top:20px;
font-size:18px;
}

.share{
margin-top:20px;
padding:10px 20px;
background:#1877f2;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
}

.restart{
margin-top:10px;
padding:10px 20px;
background:#5f9cff;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
}

.stats{
margin-top:25px;
background:#f5f5f5;
padding:15px;
border-radius:10px;
}

</style>
</head>

<body>

<div class="container">

<h1>اختبار الإدمان على الألعاب 🎮</h1>

<div class="progress">
<div class="progress-bar" id="progress"></div>
</div>

<h3 id="question"></h3>

<div class="answers" id="answers"></div>

<div class="result" id="result"></div>

<button class="share" id="shareBtn" style="display:none" onclick="shareResult()">
مشاركة النتيجة
</button>

<button class="restart" id="restartBtn" style="display:none" onclick="restart()">
إعادة الاختبار
</button>

<div class="stats" id="statsBox"></div>

</div>

<script>

const quiz=[

{q:"كم ساعة تقضي يوميًا في الألعاب؟",a:["أقل من ساعة","1-3 ساعات","أكثر من 3 ساعات"]},
{q:"ماذا تشعر عندما لا تستطيع اللعب؟",a:["لا شيء","ملل","توتر"]},
{q:"هل تؤثر الألعاب على دراستك؟",a:["لا","قليلاً","كثيراً"]},
{q:"هل تسهر بسبب الألعاب؟",a:["نادراً","أحياناً","كثيراً"]},
{q:"هل تفضل اللعب على الخروج مع الأصدقاء؟",a:["لا","أحياناً","نعم"]},
{q:"هل حاولت تقليل اللعب؟",a:["لا أحتاج","قليلاً","لم أستطع"]},
{q:"هل تفكر في الألعاب حتى عندما لا تلعب؟",a:["نادراً","أحياناً","كثيراً"]},
{q:"هل تنزعج عندما يطلب منك أحد التوقف؟",a:["لا","قليلاً","كثيراً"]},
{q:"هل جربت المخدرات الرقمية؟",a:["لا","سمعت عنها","جربتها"]},
{q:"لماذا تلعب غالبًا؟",a:["للترفيه","لقتل الوقت","للهروب من التوتر"]}

];

let current=0;
let score=0;
let resultText="";

function loadQuestion(){

document.getElementById("question").innerText=quiz[current].q;

let answersHTML="";

quiz[current].a.forEach((ans,i)=>{
answersHTML+=`<button onclick="answer(${i+1})">${ans}</button>`;
});

document.getElementById("answers").innerHTML=answersHTML;

let progress=(current/quiz.length)*100;
document.getElementById("progress").style.width=progress+"%";

}

function answer(points){

score+=points;
current++;

if(current<quiz.length){
loadQuestion();
}else{
showResult();
}

}

function showResult(){

document.getElementById("answers").style.display="none";
document.getElementById("question").style.display="none";
document.getElementById("progress").style.width="100%";

let type="";

if(score<=15){

resultText="🟢 استخدام صحي للألعاب. أنت تتحكم في وقت اللعب ولا يؤثر على حياتك.";
type="low";

}

else if(score<=22){

resultText="🟡 استخدام متوسط للألعاب. حاول تحديد وقت
