<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>M-Pesa Calculator</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { 
      font-family: Arial, sans-serif; 
      margin: 20px; 
      background: #f9f9f9; 
    }
    h2 { text-align: center; color: #2c3e50; }
    .container {
      max-width: 400px;
      margin: auto;
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    label { display: block; margin-top: 10px; }
    input {
      width: 100%;
      padding: 12px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 16px;
    }
    button {
      width: 100%;
      padding: 14px;
      margin-top: 15px;
      background: #27ae60;
      color: white;
      border: none;
      border-radius: 6px;
      font-size: 18px;
      cursor: pointer;
    }
    button:hover { background: #219150; }
    .result {
      margin-top: 20px;
      font-size: 16px;
      background: #ecf0f1;
      padding: 15px;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>M-Pesa Calculator</h2>
    
    <label>Amount to Send/Withdraw:</label>
    <input type="number" id="amount" placeholder="Enter amount">
    
    <label>Your Balance:</label>
    <input type="number" id="balance" placeholder="Enter balance">
    
    <button onclick="calculate()">Calculate</button>
    
    <div class="result" id="output"></div>
  </div>

  <script>
    const tariffs = [
      {min: 1, max: 100, fee: 10},
      {min: 101, max: 500, fee: 15},
      {min: 501, max: 1000, fee: 25},
      {min: 1001, max: 2500, fee: 40},
      {min: 2501, max: 5000, fee: 55},
      {min: 5001, max: 10000, fee: 80}
    ];
    
    function getFee(amount) {
      for (let t of tariffs) {
        if (amount >= t.min && amount <= t.max) return t.fee;
      }
      return null;
    }
    
    function calculate() {
      let amount = parseFloat(document.getElementById("amount").value);
      let balance = parseFloat(document.getElementById("balance").value);
      let fee = getFee(amount);
      
      if (!amount || !balance) {
        document.getElementById("output").innerText = "Please enter both amount and balance.";
        return;
      }
      
      if (fee === null) {
        document.getElementById("output").innerText = "Amount not supported in tariff table.";
        return;
      }
      
      let totalCost = amount + fee;
      let newBalance = balance - totalCost;
      
      document.getElementById("output").innerText =
        `Amount: KES ${amount}\nFee: KES ${fee}\nTotal Cost: KES ${totalCost}\nNew Balance: KES ${newBalance}`;
    }
  </script>
</body>
</html>
