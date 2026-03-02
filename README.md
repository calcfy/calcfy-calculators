# CalcFy Calculators

A lightweight, zero-dependency JavaScript library for financial, health, and trading calculations.


---

## Installation
```bash
npm install calcfy-calculators
```

## Usage
```javascript
const calcfy = require('calcfy-calculators');

// EMI Calculator
const emi = calcfy.calculateEMI(500000, 8.5, 240);
// { emi: 4340.08, totalAmount: 1041619.2, totalInterest: 541619.2 }

// Lot Size Calculator (Forex)
const lot = calcfy.calculateLotSize(10000, 1, 20, 10);
// { lotSize: 0.5, riskAmount: 100, units: 50000 }

// BMI Calculator
const bmi = calcfy.calculateBMI(70, 175);
// { bmi: 22.9, category: 'Normal' }
```

## Available Calculators

💰 **Finance:** EMI, SIP, GST, Compound Interest, ROI, FD

❤️ **Health:** BMI, BMR

📊 **Trading:** Forex Lot Size

For 47+ visual calculators 
## Contact
- 📧 calcfycc@gmail.com

## License
MIT © [CalcFy](https://calcfy.cc)
