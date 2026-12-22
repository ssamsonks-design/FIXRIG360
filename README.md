
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FIXRIG360 - GPS Tracking | Kokopo</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif;margin:0;padding:0}
body{background:#0f172a;color:#fff}
header{background:#dc2626;padding:12px 18px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap}
header h1{font-size:20px} header p{font-size:12px;opacity:.9}
.top{display:flex;gap:12px;padding:12px;flex-wrap:wrap}
.card{background:#1e293b;padding:12px 18px;border-radius:10px;flex:1;min-width:140px;text-align:center}
.card b{font-size:22px;display:block}
.green{color:#22c55e}.amber{color:#f59e0b}.red{color:#ef4444}.blue{color:#38bdf8}
.main{display:flex;height:calc(100vh - 150px);gap:12px;padding:0 12px 12px}
.left{width:340px;background:#1e293b;border-radius:12px;overflow-y:auto;padding:12px}
#map{flex:1;border-radius:12px;min-height:400px}
.vehicle{background:#0f172a;padding:12px;border-radius:10px;margin-bottom:10px;cursor:pointer;border-left:5px solid #22c55e}
.vehicle.active{outline:2px solid #38bdf8}
.vehicle.idle{border-left-color:#f59e0b} .vehicle.overspeed{border-left-color:#ef4444}
.vehicle b{font-size:14px} .vehicle p{font-size:12px;color:#cbd5e1;line-height:1.6}
.badge{float:right;padding:3px 8px;border-radius:12px;font-size:11px;font-weight:bold;background:#22c55e;color:#000}
.idle .badge{background:#f59e0b} .overspeed .badge{background:#ef4444;color:#fff}
input{width:100%;padding:10px;border-radius:8px;border:1px solid #334155;background:#0f172a;color:#fff;margin-bottom:10px}
.btn{width:100%;padding:10px;border:none;border-radius:8px;font-weight:bold;cursor:pointer;background:#2563eb;color:#fff;margin-top:5px}
.alerts{margin-top:12px;font-size:12px}
.alerts div{background:#7f1d1d;padding:8px;border-radius:6px;margin-bottom:6px}
@media(max-width:800px){.main{flex-direction:column;height:auto}.left{width:100%}#map{height:400px}}
</style>
</head>
<body>

<header>
<div><h1>📍 FIXRIG360 - GPS TRACKING</h1><p>Kokopo Terminal | Fleet Monitoring System</p></div>
<div style="text-align:right"><b id="clock">--:--:--</b><p style="color:#4ade80">● LIVE TRACKING ON</p></div>
</header>

<div class="top">
<div class="card">TOTAL VEHICLES<b class="blue" id="totalV">0</b></div>
<div class="card">MOVING<b class="green" id="moving">0</b></div>
<div class="card">IDLE / STOPPED<b class="amber" id="idle">0</b></div>
<div class="card">OVERSPEED ⚠️<b class="red" id="over">0</b></div>
</div>

<div class="main">
<div class="left">
<input type="text" id="search" placeholder="🔍 Search vehicle / driver / plate..." onkeyup="renderList()">
<div id="vehicleList"></div>
<button class="btn" onclick="centerAll()">📍 Show All Vehicles</button>
<button class="btn" style="background:#16a34a" onclick="addVehicle()">+ Add Vehicle</button>
<div class="alerts"><b>🚨 LIVE ALERTS</b><div id="alertBox">No alerts yet</div></div>
<div style="font-size:12px;color:#94a3b8;margin-top:10px;line-height:1.6">
<b>Geofence:</b> Kokopo Terminal<br>
<b>Speed Limit:</b> 60 km/h Town / 80 km/h Highway<br>
<b>Update:</b> Every 3 seconds (Simulated GPS)
</div>
</div>
<div id="map"></div>
</div>

<script>
// KOKOPO CENTRE: -4.3500, 152.2700 | RABAUL: -4.20, 152.18
let map = L.map('map').setView([-4.32, 152.25], 12);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{attribution:'© OpenStreetMap'}).addTo(map);

// Geofence - Kokopo Terminal
let fence = L.circle([-4.3500, 152.2680], {color:'#22c55e', fillColor:'#22c55e', fillOpacity:0.12, radius:800}).addTo(map);
fence.bindPopup("<b>KOKOPO TERMINAL - GEOFENCE</b><br>800m Radius");

let vehicles = [
{id:1, plate:"CAB-101", driver:"John Kuri", type:"Fuel Tanker - Diesel", lat:-4.350, lng:152.268, speed:0, fuel:78, status:"IDLE", route:"Kokopo Terminal"},
{id:2, plate:"CAB-205", driver:"Peter Namaliu", type:"Fuel Tanker - Petrol", lat:-4.310, lng:152.280, speed:52, fuel:62, status:"MOVING", route:"Kokopo → Rabaul"},
{id:3, plate:"CAB-318", driver:"Samson S.", type:"Fuel Tanker - Jet A-1", lat:-4.280, lng:152.180, speed:68, fuel:45, status:"MOVING", route:"Rabaul Airport → Kokopo"},
{id:4, plate:"CAB-402", driver:"David Toma", type:"Pickup - Security", lat:-4.360, lng:152.250, speed:35, fuel:85, status:"MOVING", route:"Patrol - Kokopo Town"},
{id:5, plate:"CAB-510", driver:"Paul V.", type:"Fuel Tanker - Diesel", lat:-4.420, lng:152.300, speed:0, fuel:90, status:"IDLE", route:"Kerevat - Delivery"},
{id:6, plate:"CAB-623", driver:"Moses B.", type:"Lube Truck", lat:-4.200, lng:152.170, speed:82, fuel:55, status:"OVERSPEED", route:"Rabaul → Kokopo"},
];
let markers={}, selected=null, trails={};

function getIcon(color){
return L.divIcon({className:'', html:`<div style="background:${color};width:22px;height:22px;border-radius:50%;border:3px solid white;box-shadow:0 0 8px #000;text-align:center;line-height:16px;font-size:12px">🚛</div>`, iconSize:[22,22]});
}

function renderList(){
let q=document.getElementById('search').value.toLowerCase();
let list=document.getElementById('vehicleList'); list.innerHTML='';
let mv=0, id=0, ov=0;
vehicles.forEach(v=>{
if(q && !(v.plate.toLowerCase().includes(q)||v.driver.toLowerCase().includes(q))) return;
let cls=v.status=='IDLE'?'idle':v.status=='OVERSPEED'?'overspeed':'';
if(v.status=='MOVING') mv++; if(v.status=='IDLE') id++; if(v.status=='OVERSPEED') ov++;
list.innerHTML+=`<div class="vehicle ${cls} ${selected==v.id?'active':''}" onclick="focusVehicle(${v.id})">
<span class="badge">${v.status}</span><b>${v.plate} - ${v.type}</b>
<p>👨 Driver: ${v.driver}<br>🚀 Speed: ${v.speed} km/h &nbsp;|&nbsp; ⛽ Fuel: ${v.fuel}%<br>📍 ${v.route}<br>🛰️ ${v.lat.toFixed(5)}, ${v.lng.toFixed(5)}</p>
</div>`;
});
document.getElementById('totalV').innerText=vehicles.length;
document.getElementById('moving').innerText=mv;
document.getElementById('idle').innerText=id;
document.getElementById('over').innerText=ov;
}

function updateMap(){
vehicles.forEach(v=>{
let color=v.status=='OVERSPEED'?'#ef4444':v.status=='IDLE'?'#f59e0b':'#22c55e';
if(!markers[v.id]){
markers[v.id]=L.marker([v.lat,v.lng],{icon:getIcon(color)}).addTo(map);
trails[v.id]=L.polyline([[v.lat,v.lng]],{color:color,weight:3}).addTo(map);
}
markers[v.id].setLatLng([v.lat,v.lng]);
markers[v.id].setIcon(getIcon(color));
markers[v.id].bindPopup(`<b>${v.plate}</b><br>Driver: ${v.driver}<br>Speed: ${v.speed} km/h<br>Fuel: ${v.fuel}%<br>Status: ${v.status}<br>Route: ${v.route}`);
trails[v.id].addLatLng([v.lat,v.lng]);
});
}

function focusVehicle(id){
selected=id; let v=vehicles.find(x=>x.id==id);
map.setView([v.lat,v.lng],15); renderList();
}
function centerAll(){ map.setView([-4.32,152.25],12); selected=null; renderList(); }

function addVehicle(){
let plate=prompt('Plate No: e.g. CAB-999'); if(!plate) return;
let driver=prompt('Driver Name:'); if(!driver) return;
vehicles.push({id:Date.now(),plate:plate,driver:driver,type:"Fuel Tanker",lat:-4.35+Math.random()*0.05,lng:152.27+Math.random()*0.05,speed:0,fuel:100,status:"IDLE",route:"Kokopo Terminal"});
renderList(); updateMap();
}

function addAlert(msg){
let box=document.getElementById('alertBox');
if(box.innerText=='No alerts yet') box.innerHTML='';
box.innerHTML=`<div>${new Date().toLocaleTimeString()} - ${msg}</div>`+box.innerHTML;
}

// Simulate GPS movement
setInterval(()=>{
vehicles.forEach(v=>{
if(v.status=='IDLE' && Math.random()>0.85) v.status='MOVING';
if(v.status=='MOVING' || v.status=='OVERSPEED'){
v.lat+=(Math.random()-0.4)*0.008;
v.lng+=(Math.random()-0.4)*0.008;
v.speed=Math.floor(30+Math.random()*55);
v.fuel=Math.max(5, v.fuel-0.1);
if(v.speed>80 && v.status!='OVERSPEED'){ v.status='OVERSPEED'; addAlert(`⚠️ OVERSPEED: ${v.plate} - ${v.driver} at ${v.speed} km/h`); }
else if(v.speed<=80 && v.status=='OVERSPEED') v.status='MOVING';
if(Math.random()>0.92){ v.status='IDLE'; v.speed=0; addAlert(`📍 ${v.plate} stopped - Geofence check`); }
}
});
renderList(); updateMap();
},3000);

setInterval(()=>{document.getElementById('clock').innerText=new Date().toLocaleTimeString();},1000);
renderList(); updateMap();
</script>
</body>
</html>
