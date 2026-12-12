
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Loan Calculator</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 25px 15px;
    font-family: Arial, sans-serif;
    background: #f1f4f9;
    color: #263445;
}

.container {
    max-width: 480px;
    margin: 30px auto;
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.08);
}

.header {
    text-align: center;
    margin-bottom: 25px;
}

.header h1 {
    color: #173c68;
    margin-bottom: 8px;
}

.header p {
    color: #777;
    font-size: 14px;
}

label {
    display: block;
    font-weight: bold;
    margin: 18px 0 8px;
}

input, select {
    width: 100%;
    padding: 13px;
    border: 1px solid #ccd4df;
    border-radius: 7px;
    font-size: 16px;
    outline: none;
}

input:focus, select:focus {
    border-color: #2465a5;
}

.fixed-rate {
    background: #edf3fa;
    padding: 13px;
    border-radius: 7px;
    font-weight: bold;
    color: #173c68;
}

.results {
    background: #f5f7fa;
    padding: 18px;
    border-radius: 10px;
    margin-top: 25px;
}

.result-row {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    padding: 11px 0;
    border-bottom: 1px solid #e1e5eb;
    font-size: 14px;
}

.result-row:last-child {
    border-bottom: none;
}

.total {
    background: #173c68;
    color: white;
    padding: 18px;
    margin-top: 15px;
    border-radius: 10px;
    text-align: center;
}

.total p {
    margin: 8px 0;
}

.total h2 {
    margin: 5px 0;
    font-size: 27px;
}

.payment {
    background: #e7f3eb;
    color: #176437;
    padding: 18px;
    margin-top: 12px;
    border-radius: 10px;
    text-align: center;
}

.payment h2 {
    margin: 8px 0 3px;
    font-size: 26px;
}

button {
    width: 100%;
    padding: 14px;
    margin-top: 20px;
    border: none;
    border-radius: 7px;
    background: #173c68;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #24578d;
}

.footer {
    text-align: center;
    font-size: 12px;
    color: #888;
    margin-top: 25px;
}

@media(max-width: 400px) {
    .container {
        padding: 20px;
    }
}
</style>
</head>

<body>

<div class="container">

    <div class="header">
        <h1>Loan Calculator</h1>
        <p>Calculate your loan and payment schedule</p>
    </div>

    <label for="loanAmount">Loan Amount (PHP)</label>
    <input type="number" id="loanAmount"
           min="0" step="0.01"
           placeholder="Enter loan amount"
           value="15000"
           oninput="calculateLoan()">

    <label for="loanPeriod">Loan Period</label>
    <select id="loanPeriod" onchange="calculateLoan()">
        <option value="1">1 Month - 2 Cut-offs (4 Weeks)</option>
        <option value="2">2 Months - 4 Cut-offs (8 Weeks)</option>
        <option value="3" selected>3 Months - 6 Cut-offs (12 Weeks)</option>
    </select>

    <label>Monthly Interest Rate</label>
    <div class="fixed-rate">5% (Fixed Interest)</div>

    <div class="results">

        <div class="result-row">
            <span>Loan Amount</span>
            <strong id="displayLoan">₱15,000.00</strong>
        </div>

        <div class="result-row">
            <span>Loan Period</span>
            <strong id="displayPeriod">3 Months</strong>
        </div>

        <div class="result-row">
            <span>Number of Cut-offs</span>
            <strong id="displayCuts">6</strong>
        </div>

        <div class="result-row">
            <span>Monthly Interest</span>
            <strong id="monthlyInterest">₱750.00</strong>
        </div>

        <div class="result-row">
            <span>Total Interest</span>
            <strong id="totalInterest">₱2,250.00</strong>
        </div>

    </div>

    <div class="total">
        <p>TOTAL AMOUNT PAYABLE</p>
        <h2 id="totalPayable">₱17,250.00</h2>
    </div>

    <div class="payment">
        <p>PAYABLE PER CUT-OFF</p>
        <h2 id="perCutoff">₱2,875.00</h2>
        <small id="paymentInfo">6 payments • Every 2 weeks</small>
    </div>

    <button onclick="resetCalculator()">Reset Calculator</button>

    <div class="footer">
        <p>Loan Calculator | Philippine Peso (PHP)</p>
    </div>

</div>

<script>
function peso(amount) {
    return new Intl.NumberFormat('en-PH', {
        style: 'currency',
        currency: 'PHP',
        minimumFractionDigits: 2
    }).format(amount);
}

function calculateLoan() {

    const amountInput = document.getElementById("loanAmount");
    const periodInput = document.getElementById("loanPeriod");

    const amount = Math.max(0, Number(amountInput.value) || 0);
    const months = Number(periodInput.value);
    const rate = 0.05;

    const monthlyInterest = amount * rate;
    const totalInterest = monthlyInterest * months;
    const totalPayable = amount + totalInterest;
    const cutoffs = months * 2;
    const payment = totalPayable / cutoffs;

    document.getElementById("displayLoan").textContent =
        peso(amount);

    document.getElementById("displayPeriod").textContent =
        months + (months === 1 ? " Month" : " Months");

    document.getElementById("displayCuts").textContent =
        cutoffs;

    document.getElementById("monthlyInterest").textContent =
        peso(monthlyInterest);

    document.getElementById("totalInterest").textContent =
        peso(totalInterest);

    document.getElementById("totalPayable").textContent =
        peso(totalPayable);

    document.getElementById("perCutoff").textContent =
        peso(payment);

    document.getElementById("paymentInfo").textContent =
        cutoffs + " payments • Every 2 weeks";
}

function resetCalculator() {
    document.getElementById("loanAmount").value = 15000;
    document.getElementById("loanPeriod").value = 3;
    calculateLoan();
}

calculateLoan();
</script>

</body>
</html>
