# SS-DYNAMIC-WHATSAPP-AUTOMATION
SS DYNAMIC WHATSAPP MARKETING
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SS DYNAMIC Customer Management System</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#050505;
color:white;
}

header{
background:#111;
padding:20px;
text-align:center;
border-bottom:4px solid #ff0000;
}

header h1{
color:#ff0000;
font-size:40px;
}

header p{
color:#ccc;
}

.container{
width:95%;
max-width:1400px;
margin:auto;
padding:20px;
}

.dashboard{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
margin-bottom:30px;
}

.card{
background:#111;
padding:20px;
border:1px solid #ff0000;
border-radius:10px;
text-align:center;
}

.card h2{
color:#ff0000;
font-size:35px;
}

.section{
background:#111;
padding:20px;
border-radius:10px;
margin-bottom:20px;
}

.section h2{
color:#ff0000;
margin-bottom:15px;
}

input,select,textarea{
width:100%;
padding:12px;
margin:8px 0;
border:none;
border-radius:5px;
}

button{
padding:12px 20px;
border:none;
cursor:pointer;
font-weight:bold;
border-radius:5px;
margin:5px;
}

.btn-red{
background:#ff0000;
color:white;
}

.btn-green{
background:#25D366;
color:white;
}

.btn-blue{
background:#0099ff;
color:white;
}

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
}

table th{
background:#ff0000;
padding:10px;
}

table td{
padding:10px;
border-bottom:1px solid #333;
}

table tr:hover{
background:#222;
}

.search-box{
display:grid;
grid-template-columns:2fr 1fr;
gap:10px;
margin-bottom:15px;
}

footer{
text-align:center;
padding:20px;
margin-top:30px;
background:#111;
border-top:4px solid #ff0000;
}

.hero{
height:250px;
background:
linear-gradient(rgba(0,0,0,.75),rgba(0,0,0,.75)),
url('https://images.unsplash.com/photo-1518770660439-4636190af475');
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
}

.hero h1{
font-size:50px;
color:#ff0000;
}

@media(max-width:768px){

.search-box{
grid-template-columns:1fr;
}

.hero h1{
font-size:30px;
}

}

</style>
</head>

<body>

<header>
<h1>SS DYNAMIC</h1>
<p>Customer Management System</p>
</header>

<section class="hero">
<div>
<h1>SS DYNAMIC CUSTOMER DATABASE</h1>
<p>Manage Customers Professionally</p>
</div>
</section>

<div class="container">

<div class="dashboard">

<div class="card">
<h3>Total Customers</h3>
<h2 id="totalCustomer">0</h2>
</div>

<div class="card">
<h3>SS DYNAMIC FIX</h3>
<h2 id="fixCount">0</h2>
</div>

<div class="card">
<h3>SS DYNAMIC TOOLS</h3>
<h2 id="toolsCount">0</h2>
</div>

<div class="card">
<h3>SS DYNAMIC CARGO</h3>
<h2 id="cargoCount">0</h2>
</div>

</div>

<div class="section">

<h2>Add Customer</h2>

<input type="text" id="name" placeholder="Customer Name">

<input type="text" id="phone" placeholder="WhatsApp Number">

<input type="email" id="email" placeholder="Email">

<select id="category">
<option>SS DYNAMIC FIX</option>
<option>SS DYNAMIC TOOLS</option>
<option>SS DYNAMIC CARGO</option>
<option>SENSEI BORONG CHINA</option>
</select>

<textarea id="notes" placeholder="Notes"></textarea>

<button class="btn-red" onclick="addCustomer()">
Add Customer
</button>

<button class="btn-blue" onclick="exportCSV()">
Export CSV
</button>

</div>

<div class="section">

<h2>Customer List</h2>

<div class="search-box">

<input type="text" id="searchInput"
placeholder="Search Customer..."
onkeyup="renderTable()">

<select id="filterCategory" onchange="renderTable()">

<option value="">All Categories</option>
<option>SS DYNAMIC FIX</option>
<option>SS DYNAMIC TOOLS</option>
<option>SS DYNAMIC CARGO</option>
<option>SENSEI BORONG CHINA</option>

</select>

</div>

<table>

<thead>

<tr>
<th>Name</th>
<th>Phone</th>
<th>Category</th>
<th>Action</th>
</tr>

</thead>

<tbody id="customerTable"></tbody>

</table>

</div>

</div>

<footer>

<h3>SS DYNAMIC CUSTOMER MANAGEMENT SYSTEM</h3>

<p>Professional Dashboard</p>

</footer>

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

let email =
document.getElementById("email").value;

let category =
document.getElementById("category").value;

let notes =
document.getElementById("notes").value;

if(name=="" || phone==""){
alert("Please fill required fields");
return;
}

customers.push({
name,
phone,
email,
category,
notes
});

saveData();
renderTable();

document.getElementById("name").value="";
document.getElementById("phone").value="";
document.getElementById("email").value="";
document.getElementById("notes").value="";

}

function deleteCustomer(index){

if(confirm("Delete customer?")){

customers.splice(index,1);

saveData();

renderTable();

}

}

function openWhatsApp(phone){

let message =
"Hello from SS DYNAMIC";

window.open(
"https://wa.me/"+phone+
"?text="+encodeURIComponent(message)
);

}

function renderTable(){

let search =
document.getElementById("searchInput")
.value.toLowerCase();

let filter =
document.getElementById("filterCategory")
.value;

let table =
document.getElementById("customerTable");

table.innerHTML="";

let fix=0;
let tools=0;
let cargo=0;

customers.forEach((customer,index)=>{

if(
customer.name.toLowerCase().includes(search)
||
customer.phone.includes(search)
){

if(filter=="" ||
customer.category==filter){

table.innerHTML += `
<tr>
<td>${customer.name}</td>
<td>${customer.phone}</td>
<td>${customer.category}</td>
<td>

<button
class="btn-green"
onclick="openWhatsApp('${customer.phone}')">
WhatsApp
</button>

<button
class="btn-red"
onclick="deleteCustomer(${index})">
Delete
</button>

</td>
</tr>
`;

}

}

if(customer.category=="SS DYNAMIC FIX")
fix++;

if(customer.category=="SS DYNAMIC TOOLS")
tools++;

if(customer.category=="SS DYNAMIC CARGO")
cargo++;

});

document.getElementById("totalCustomer")
.innerHTML = customers.length;

document.getElementById("fixCount")
.innerHTML = fix;

document.getElementById("toolsCount")
.innerHTML = tools;

document.getElementById("cargoCount")
.innerHTML = cargo;

}

function exportCSV(){

let csv =
"Name,Phone,Email,Category,Notes\n";

customers.forEach(c=>{

csv +=
`${c.name},${c.phone},${c.email},${c.category},${c.notes}\n`;

});

let blob =
new Blob([csv],
{type:'text/csv'});

let a =
document.createElement('a');

a.href =
URL.createObjectURL(blob);

a.download =
"SS_DYNAMIC_CUSTOMERS.csv";

a.click();

}

renderTable();

</script>

</body>
