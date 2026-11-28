# Gym-manager-pro-
Professional Gym Management App

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gym Manager Pro</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#10131b;color:white;font-family:Arial,sans-serif}
header{background:#191f2d;padding:22px}
h1{margin:0;color:#60a5fa;font-size:25px}
header p{color:#aaa;margin-bottom:0}
main{padding:18px;max-width:700px;margin:auto}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.card{background:#1c2433;padding:18px;border-radius:14px}
.card small{color:#aaa}
.card h2{margin-bottom:0;color:#60a5fa}
section{background:#1c2433;padding:18px;border-radius:14px;margin-top:18px}
input{width:100%;padding:13px;margin:7px 0;background:#10131b;color:white;border:1px solid #444;border-radius:8px}
button{padding:12px;background:#2563eb;color:white;border:0;border-radius:8px;margin-top:8px;cursor:pointer}
.member{padding:12px;border-bottom:1px solid #444}
.due{color:#f87171}
.paid{color:#4ade80}
</style>
</head>
<body>
<header>
<h1>GYM MANAGER PRO</h1>
<p>Professional Gym Management</p>
</header>
<main>
<h2>Dashboard</h2>
<div class="cards">
<div class="card"><small>Total Members</small><h2 id="total">0</h2></div>
<div class="card"><small>Fees Collected</small><h2 id="income">₹0</h2></div>
<div class="card"><small>Fees Pending</small><h2 id="pending">0</h2></div>
<div class="card"><small>Attendance Today</small><h2 id="attendance">0</h2></div>
</div>

<section>
<h3>➕ Add New Member</h3>
<input id="name" placeholder="Member Name">
<input id="phone" placeholder="Phone Number" type="tel">
<input id="fee" placeholder="Monthly Fee ₹" type="number">
<button onclick="addMember()">Add Member</button>
</section>

<section>
<h3>👥 Members List</h3>
<div id="members">No members added yet.</div>
</section>
</main>
<script>
let members=JSON.parse(localStorage.getItem("gymMembers")||"[]");
function save(){
localStorage.setItem("gymMembers",JSON.stringify(members));
render();
}
function addMember(){
let name=document.getElementById("name").value.trim();
let phone=document.getElementById("phone").value.trim();
let fee=Number(document.getElementById("fee").value);
if(!name||!phone||fee<=0){alert("Please enter valid details");return;}
members.push({name,phone,fee,paid:false,attendance:[]});
document.getElementById("name").value="";
document.getElementById("phone").value="";
document.getElementById("fee").value="";
save();
}
function pay(i){
members[i].paid=true;
save();
}
function mark(i){
let today=new Date().toLocaleDateString();
if(!members[i].attendance.includes(today)){
members[i].attendance.push(today);
save();
}else{alert("Attendance already marked today");}
}
function render(){
document.getElementById("total").textContent=members.length;
document.getElementById("income").textContent="₹"+members.filter(m=>m.paid).reduce((s,m)=>s+m.fee,0);
document.getElementById("pending").textContent=members.filter(m=>!m.paid).length;
let today=new Date().toLocaleDateString();
document.getElementById("attendance").textContent=members.filter(m=>m.attendance.includes(today)).length;
document.getElementById("members").innerHTML=members.length?members.map((m,i)=>`
<div class="member">
<b>${escapeHTML(m.name)}</b><br>
${escapeHTML(m.phone)} | ₹${m.fee}<br>
<span class="${m.paid?'paid':'due'}">${m.paid?'PAID':'PENDING'}</span><br>
<button onclick="pay(${i})">Mark Fees Paid</button>
<button onclick="mark(${i})">Mark Attendance</button>
</div>`).join(""):"No members added yet.";
}
function escapeHTML(s){
return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
render();
</script>
</body>
</html>
