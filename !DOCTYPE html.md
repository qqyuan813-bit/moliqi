<!DOCTYPE html>  
<html lang="zh">  
<head>  
<meta charset="UTF-8">  
<title>失业人生模拟器AI版</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
body{  
    margin:0;  
    font-family:Arial;  
    background:#0b1220;  
    color:#e5e7eb;  
}  
  
.container{  
    max-width:750px;  
    margin:auto;  
    padding:12px;  
}  
  
.panel{  
    background:#111827;  
    padding:12px;  
    border-radius:12px;  
    margin-bottom:12px;  
}  
  
h3{  
    margin:6px 0;  
    color:#60a5fa;  
    font-size:15px;  
}  
  
.tag{  
    display:inline-block;  
    background:#1f2937;  
    padding:3px 7px;  
    margin:3px;  
    border-radius:6px;  
    font-size:12px;  
}  
  
button{  
    width:100%;  
    padding:10px;  
    margin:6px 0;  
    border:none;  
    border-radius:8px;  
    font-weight:bold;  
    background:#38bdf8;  
}  
  
button:hover{  
    background:#0ea5e9;  
}  
  
.section{  
    margin-bottom:8px;  
}  
  
.small{  
    font-size:12px;  
    opacity:0.8;  
    line-height:1.4;  
}  
  
.box{  
    background:#1f2937;  
    padding:10px;  
    border-radius:10px;  
    margin-top:6px;  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
  
    <div class="panel" id="status"></div>  
  
    <div class="panel" id="story"></div>  
  
    <div class="panel" id="choices"></div>  
  
</div>  
  
<script>  
  
let state = {  
    day:3,  
    hour:9,  
    location:"出租屋",  
    job:"失业中",  
  
    money:50,  
    health:50,  
    mood:50,  
    luck:50,  
  
    psych:["焦虑","自我怀疑"],  
  
    lastChoice:"",  
    lastEvent:"",  
    pathFlag:0  
};  
  
function rand(min,max){  
    return Math.floor(Math.random()*(max-min+1))+min;  
}  
  
/* =========================  
时间推进  
========================= */  
function timeFlow(){  
    state.hour += rand(1,3);  
    if(state.hour >= 24){  
        state.hour = state.hour - 24;  
        state.day++;  
    }  
}  
  
/* =========================  
心理系统  
========================= */  
function updatePsych(){  
  
    state.psych = [];  
  
    if(state.mood < 40) state.psych.push("焦虑");  
    if(state.mood < 30) state.psych.push("自我怀疑");  
    if(state.mood > 70) state.psych.push("短暂振奋");  
    if(state.mood < 20) state.psych.push("麻木");  
    if(state.money < 30) state.psych.push("经济压力");  
}  
  
/* =========================  
事件系统（核心）  
========================= */  
function generateEvent(){  
  
    let r = Math.random();  
  
    // 就业类事件  
    if(r < 0.25){  
        state.job = "求职中";  
        state.lastEvent = "📞 一家公司的HR突然打来电话，说你简历通过初筛，需要面试";  
        state.luck += 10;  
        state.pathFlag = 1;  
    }  
  
    // 拒绝/压力  
    else if(r < 0.5){  
        state.lastEvent = "📩 你投出的5份简历全部没有回复";  
        state.mood -= 10;  
        state.pathFlag = 2;  
    }  
  
    // 生存压力  
    else if(r < 0.7){  
        state.money -= 10;  
        state.lastEvent = "💸 房租扣款提醒 + 水电费到账";  
        state.pathFlag = 3;  
    }  
  
    // 机会事件  
    else{  
        state.lastEvent = "✨ 一个朋友说有兼职内推机会，但时间很紧";  
        state.luck += 5;  
        state.pathFlag = 4;  
    }  
}  
  
/* =========================  
剧情生成（严格结构）  
========================= */  
function renderStory(){  
  
    document.getElementById("story").innerHTML = `  
  
<div class="section">  
<h3>【时间地点】</h3>  
<div class="box">${"第"+state.day+"天 " + state.hour + ":00 ｜ " + state.location}</div>  
</div>  
  
<div class="section">  
<h3>【现实事件】</h3>  
<div class="box">${state.lastEvent}</div>  
</div>  
  
<div class="section">  
<h3>【隐性压力】</h3>  
<div class="box">  
银行卡余额压力：${state.money < 40 ? "明显不足" : "尚可维持"} <br>  
心理状态波动：${state.psych.join(" / ")}  
</div>  
</div>  
  
<div class="section">  
<h3>【当前状态】</h3>  
<div class="box">  
职业：${state.job}<br>  
财富：${state.money} ｜ 健康：${state.health} ｜ 情绪：${state.mood} ｜ 运气：${state.luck}  
</div>  
</div>  
  
<div class="small">  
${getImpactHint()}  
</div>  
`;  
}  
  
/* =========================  
未来影响提示  
========================= */  
function getImpactHint(){  
  
    if(state.pathFlag === 1){  
        return "⚠️ 当前选择可能影响你是否进入正式工作体系";  
    }  
    if(state.pathFlag === 2){  
        return "⚠️ 长期可能进入‘求职停滞期’";  
    }  
    if(state.pathFlag === 3){  
        return "⚠️ 财务压力可能影响后续决策稳定性";  
    }  
    if(state.pathFlag === 4){  
        return "✨ 可能触发隐藏工作机会路径";  
    }  
  
    return "你的选择正在影响人生轨迹...";  
}  
  
/* =========================  
选择系统  
========================= */  
function apply(choice){  
  
    state.lastChoice = choice;  
  
    timeFlow();  
    generateEvent();  
    updatePsych();  
  
    if(choice === 1){  
        state.job = "稳定求职";  
        state.mood -= 5;  
    }  
  
    if(choice === 2){  
        state.job = "高压冲刺求职";  
        state.mood -= 10;  
        state.luck += 10;  
        state.money -= 5;  
    }  
  
    if(choice === 3){  
        state.job = "短暂休息调整";  
        state.mood += 10;  
        state.luck -= 5;  
    }  
  
    renderStory();  
    renderChoices();  
}  
  
/* =========================  
选择UI  
========================= */  
function renderChoices(){  
  
    document.getElementById("choices").innerHTML = `  
  
<h3>【你的选择】</h3>  
  
<button onclick="apply(1)">  
A. 稳定投递普通岗位（低风险但成长慢）  
</button>  
  
<button onclick="apply(2)">  
B. 冲刺高薪岗位（高压力高回报）  
</button>  
  
<button onclick="apply(3)">  
C. 暂时休息调整状态（缓冲但延迟进度）  
</button>  
  
<div class="small">  
提示：不同选择会影响未来职业路径锁定  
</div>  
`;  
}  
  
/* =========================  
初始化  
========================= */  
function init(){  
  
    generateEvent();  
    updatePsych();  
    renderStory();  
    renderChoices();  
}  
  
init();  
  
</script>  
  
</body>  
</html>  
