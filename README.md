# SS-DYNAMIC-WHATSAPP-AUTOMATION
SS DYNAMIC WHATSAPP MARKETING
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>SS DYNAMIC WhatsApp Marketing</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#000;
color:#fff;
}

header{
background:#111;
padding:20px;
text-align:center;
border-bottom:3px solid red;
}

header h1{
color:red;
font-size:40px;
}

.container{
width:95%;
max-width:1400px;
margin:auto;
padding:20px;
}

.card{
background:#111;
padding:20px;
border-radius:10px;
margin-bottom:20px;
border:1px solid red;
}

.card h2{
color:red;
margin-bottom:15px;
}

input,textarea{
width:100%;
padding:12px;
margin-top:10px;
border:none;
border-radius:6px;
background:#222;
color:#fff;
}

button{
background:red;
color:white;
border:none;
padding:12px 20px;
margin-top:10px;
cursor:pointer;
border-radius:5px;
font-weight:bold;
}

button:hover{
background:#cc0000;
}

.stats{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
margin-bottom:20px;
}

.stat{
background:#111;
padding:20px;
text-align:center;
border:1px solid red;
border-radius:10px;
}

.stat h3{
font-size:35px;
color:red;
}

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
}

table th{
background:red;
padding:10px;
}

table td{
border:1px solid #333;
padding:10px;
}

.search{
margin-bottom:15px;
}

.footer{
text-align:center;
padding:20px;
background:#111;
margin-top:30px;
border-top:3px solid red;
}

</style>
</head>

<body>

<header>
<h1>SS DYNAMIC</h1>
<p>WhatsApp Marketing</p>
</header>

<div class="container">

<div class="stats">

<div class="stat">
<h3 id="totalCustomer">0</h3>
<p>Total Customer</p>
</div>

<div class="stat">
<h3 id="selectedCustomer">0</h3>
<p>Selected Customer</p>
</div>

</div>

<div class="card">

<h2>Add Customer</h2>

<input type="text" id="name" placeholder="Customer Name">

<input type="text" id="phone" placeholder="WhatsApp Number">

<button onclick="addCustomer()">Add Customer</button>

</div>

<div class="card">

<h2>Marketing Message</h2>

<textarea id="message" rows="6">
*BRAND:* **
*MODEL:* **
*CODE MODEL:* **
*DAMAGE:* **
📲 WhatsApp:
01151453147</textarea>

</div>

<div class="card">

<h2>Customer List</h2>

<input
class="search"
type="text"
id="search"
placeholder="Search Customer..."
onkeyup="searchCustomer()">

<table>

<thead>
<tr>
<th>Select</th>
<th>Name</th>
<th>WhatsApp</th>
<th>Action</th>
</tr>
</thead>

<tbody id="customerTable">
</tbody>

</table>

</div>

<div class="card">

<h2>Open WhatsApp</h2>

<button onclick="sendSelected()">
Open WhatsApp For Selected Customer
</button>

</div>

</div>

<div class="footer">
SS DYNAMIC WhatsApp</div>

<script>

let customers =
JSON.parse(localStorage.getItem("customers")) || [];

function saveData(){
localStorage.setItem(
"customers",
JSON.stringify(customers)
);
}

function addCustomer(){

let name =
document.getElementById("name").value;

let phone =
document.getElementById("phone").value;

if(name=="" || phone==""){
alert("Fill all fields");
return;
}

customers.push({
name:name,
phone:phone
});

saveData();
renderTable();

document.getElementById("name").value="";
document.getElementById("phone").value="";

}

function renderTable(){

let table =
document.getElementById("customerTable");

table.innerHTML="";

customers.forEach((c,index)=>{

table.innerHTML += `
<tr>
<td>
<input
type="checkbox"
class="selectCustomer"
value="${index}">
</td>

<td>${c.name}</td>

<td>${c.phone}</td>

<td>
<button onclick="openSingle('${c.phone}')">
WhatsApp
</button>
</td>
</tr>
`;

});

document.getElementById("totalCustomer")
.innerText = customers.length;

}

function openSingle(phone){

let msg =
encodeURIComponent(
document.getElementById("message").value
);

window.open(
`https://wa.me/${phone}?text=${msg}`
);

}

function sendSelected(){

let checks =
document.querySelectorAll(
".selectCustomer:checked"
);

document.getElementById("selectedCustomer")
.innerText = checks.length;

let msg =
encodeURIComponent(
document.getElementById("message").value
);

checks.forEach(c=>{

let customer =
customers[c.value];

window.open(
`https://wa.me/${customer.phone}?text=${msg}`
);

});

}

function searchCustomer(){

let keyword =
document.getElementById("search")
.value.toLowerCase();

let rows =
document.querySelectorAll("#customerTable tr");

rows.forEach(row=>{

let text =
row.innerText.toLowerCase();

row.style.display =
text.includes(keyword)
? ""
: "none";

});

}

renderTable();

</script>

</body>
