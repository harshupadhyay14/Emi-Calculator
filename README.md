# EMI Calculator

A simple EMI calculator built with vanilla HTML, CSS and JavaScript (no frameworks or dependencies).

**Live demo:** https://harshupadhyay14.github.io/Emi-Calculator/

<img width="959" height="413" alt="Screenshot 2026-12-11 215354" src="https://github.com/user-attachments/assets/52f150bf-fd8b-4ae0-897f-b7a3efbb89a4" />
<img width="959" height="412" alt="Screenshot 2026-12-11 215408" src="https://github.com/user-attachments/assets/a9293284-1523-43fc-99ba-a32d52f1060c" />

## Features
- Inputs: loan amount, annual interest rate, tenure (in years or months), via typed values or sliders
- Outputs: monthly EMI, total interest, total payment and number of EMIs
- Principal vs interest split bar
- Year-wise repayment schedule (principal paid, interest paid, remaining balance)
- Input validation with clear error messages, including 0% interest handling
- Indian number formatting (₹5,00,000)
- Responsive layout with automatic dark mode

## Formula
EMI = P × r × (1+r)^n / ((1+r)^n − 1)

- P = loan amount (principal)
- r = monthly interest rate = annual rate / 12 / 100
- n = tenure in months

Example: ₹5,00,000 at 10.5% for 5 years gives an EMI of about ₹10,747.

## Run locally
Download `index.html` and open it in any browser. No build step needed.

## Notes
The tip on the page about on-time EMI payments and CIBIL scores is based on Credit Samadhaan's guide: https://creditsamadhaan.com/guides/how-to-improve-cibil-score/
