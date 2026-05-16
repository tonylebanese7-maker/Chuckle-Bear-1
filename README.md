# Chuckle-Bear-1
A game about food 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Burger Shack Tycoon</title>
<style>
body {
  font-family: Arial;
  background: #f4e2c6;
  text-align: center;
}

#game {
  width: 420px;
  margin: auto;
  background: white;
  padding: 15px;
  border-radius: 12px;
  box-shadow: 0 0 10px #999;
}

#grill {
  width: 200px;
  height: 120px;
  background: #444;
  margin: 15px auto;
  border-radius: 10px;
  cursor: pointer;
  color: white;
  line-height: 120px;
}

button {
  padding: 10px;
  margin: 5px;
  cursor: pointer;
}

.customer {
  font-size: 14px;
  margin-top: 10px;
}
</style>
</head>

<body>

<div id="game">
  <h2>🍔 Burger Shack Tycoon</h2>
  <p>💰 Money: $<span id="money">0</span></p>
  <p>⭐ Customers: <span id="customers">0</span></p>

  <div id="grill" onclick="cook()">CLICK TO COOK</div>

  <button onclick="upgradeGrill()">🔥 Upgrade Grill ($20)</button>
  <button onclick="newCustomer()">👤 Add Customer</button>

  <div class="customer" id="msg"></div>
</div>

<script>
let money = 0;
let value = 5;
let customers = 0;

function update() {
  document.getElementById("money").innerText = money;
  document.getElementById("customers").innerText = customers;
}

function cook() {
  if (customers > 0) {
    money += value;
    customers--;
    document.getElementById("msg").innerText = "Customer served +$" + value;
  } else {
    document.getElementById("msg").innerText = "No customers waiting!";
  }
  update();
}

function upgradeGrill() {
  if (money >= 20) {
    money -= 20;
    value += 5;
    document.getElementById("msg").innerText = "Grill upgraded!";
    update();
  } else {
    alert("Not enough money!");
  }
}

function newCustomer() {
  customers++;
  document.getElementById("msg").innerText = "New customer arrived!";
  update();
}

update();
</script>

</body>
</html>
