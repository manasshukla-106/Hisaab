<div align="center">

# 👥 HISAAB

### Split Expenses With Your Squad

**Every hostel room, trip, and group order ends with the same headache — who owes whom. HISAAB settles it for you with the fewest transactions.**

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![LocalStorage](https://img.shields.io/badge/Storage-LocalStorage-blue?style=for-the-badge&logo=databricks&logoColor=white)
![Offline First](https://img.shields.io/badge/Offline-First-green?style=for-the-badge&logo=offline&logoColor=white)

</div>

---

## 📌 Overview

**HISAAB** is a lightweight, zero-dependency, privacy-first personal expense-splitting application. Built entirely with pure vanilla technologies (HTML, CSS, and ES6+ JavaScript), it empowers groups of friends, roommates, and travelers to log shared expenses and automatically calculate balances.

What makes HISAAB unique is its built-in **greedy debt-simplification engine**. Instead of generating endless cross-payments, HISAAB employs a smart matchmaking pipeline to settle the entire group's debts using the **absolute minimum number of transactions**. 

Because it operates fully on the client side, all data is stored securely in your browser's `localStorage` — meaning **no sign-ups, no tracking, and 100% offline functionality**.

---

## ✨ Features

| Feature | Description |
|---|---|
| **👥 Multi-Group Workspace** | Create and manage multiple active groups (e.g., "Goa Trip", "Flat 4B", "Squad Dinner") and switch between them instantly. |
| **🙋‍♂️ Member Management** | Add or remove members dynamically from each group. Automatic avatar color generation hashes member names into sleek, distinct gradients. |
| **💸 Easy Expense Logging** | Simple, intuitive form to add who paid, how much, and what for. All expenses are divided equally among group members. |
| **📈 Live Summary Stats** | Dashboard metrics tracking total spent, member counts, total expenses, and the number of transactions needed to settle up. |
| **⚖️ Live Balance Sheets** | Instant visualization of who gets money back and who owes, paired with responsive progress bars relative to the largest debtor/creditor. |
| **✅ Greedy Settle-Up** | A debt-minimization engine that eliminates loops and organizes payments so your squad settles up cleanly with the fewest exchanges. |
| **🧾 Ledger & Search** | Full-featured transaction ledger with on-the-fly search indexing and sorting (Newest first, Oldest first, High to Low, Low to High). |
| **✏️ Full CRUD Capability** | Edit or delete expenses on the fly; HISAAB instantly updates all calculations, balances, and settlement flows. |
| **🔒 Zero-Server Privacy** | No databases, no clouds, and no accounts. Everything is sandboxed directly in your browser's local sandbox. |

---

## 🛠️ Tech Stack

```
Frontend       Semantic HTML5 · CSS Variables & Flexbox/Grid (No Tailwind/Bootstrap)
Scripting      ES6+ Vanilla JavaScript (Document Object Model, Event Delegation)
Persistence    HTML5 LocalStorage API (Private & Instantaneous)
Typography     System-UI Fallbacks (Segoe UI, Roboto, Arial)
Deployment     Serverless Hostable (GitHub Pages, Netlify, Vercel)
```

---

## 📂 Project Structure

One of HISAAB's greatest achievements is its incredibly lightweight, modular footprint:

```
Hisaab/
├── index.html       # Single-page application UI with inline CSS styles
├── app.js           # Core state controller, event handlers, and debt algorithm
└── README.md        # Documentation
```

---

## 🚀 Getting Started

HISAAB is a static web application. It requires **no installations**, **no build steps**, and **no server setup**.

### 1. Run it Locally

Simply clone the repository and open `index.html` in your web browser of choice:

```bash
# Clone the repository
git clone https://github.com/<your-username>/Hisaab.git
cd Hisaab

# Open in your default browser (macOS)
open index.html

# Open in your default browser (Windows)
start index.html
```

### 2. Live Server / Development (Optional)

If you're using VS Code, you can right-click `index.html` and select **Open with Live Server**. Alternatively, run a basic local Python server:

```bash
python -m http.server 8000
```
Then visit **`http://localhost:8000`** in your browser.

---

## 📄 How It Works

### Architecture Flow

HISAAB operates in a unidirectional rendering loop:

```
User Input (Form Submission / Modal Actions)
                 │
                 ▼
         State Modification (state.groups, state.expenses)
                 │
                 ▼
         localStorage Sync (saveGroups, saveExpenses)
                 │
                 ▼
       Recomputation Engine (computeBalances, computeSettlements)
                 │
                 ▼
       Render Pass (renderAll -> renderStats, renderBalances, etc.)
```

### Key Modules

- **`computeBalances(groupId)`**: Aggregates all expenses for a group, divides each transaction equally among members, and calculates each person's net position (what they paid minus their individual share).
- **`computeSettlements(groupId)`**: The core algorithmic module. It computes and sorts all creditors (those with a positive balance) and debtors (those with a negative balance) and matches them greedily to produce the optimized transactional path.

---

## 🧮 Settle Up — The Minimization Algorithm

To achieve the **fewest transactions**, HISAAB uses a sorted greedy approach. This resolves all cash flow loops (e.g., if A owes B, and B owes C, A can directly pay C).

Here is the underlying algorithmic flow in `app.js`:

```javascript
// 1. Compute net balances & filter creditors vs debtors
const creditors = [], debtors = [];
members.forEach(m => {
  const b = balances[m.id] || 0;
  if (b > 0.005) creditors.push({ id: m.id, name: m.name, amount: b });
  else if (b < -0.005) debtors.push({ id: m.id, name: m.name, amount: -b });
});

// 2. Sort both lists in descending order of amounts
creditors.sort((a, b) => b.amount - a.amount);
debtors.sort((a, b) => b.amount - a.amount);

// 3. Match the largest debtor with the largest creditor
let i = 0, j = 0;
while (i < creditors.length && j < debtors.length) {
  const amount = Math.min(creditors[i].amount, debtors[j].amount);
  
  transactions.push({
    fromName: debtors[j].name,
    toName: creditors[i].name,
    amount: amount
  });

  creditors[i].amount -= amount;
  debtors[j].amount -= amount;

  if (creditors[i].amount < 0.005) i++;
  if (debtors[j].amount < 0.005) j++;
}
```

### Concrete Example:
Consider a trip with Aarav, Kabir, and Diya:
- Aarav spends **₹1500** for the group. (Aarav's share is ₹500, Aarav gets back **₹1000**).
- Kabir spends **₹300** for the group. (Kabir's share is ₹500, Kabir owes **₹200**).
- Diya spends **₹0**. (Diya's share is ₹500, Diya owes **₹500**).

Without simplification, both Kabir and Diya might try to make independent payments. In a larger group, this gets incredibly messy. With HISAAB’s greedy solver:
1. **Diya** pays **₹500** to **Aarav**.
2. **Kabir** pays **₹500**... wait, Kabir's remaining owes is ₹200. Kabir pays **₹200** to **Aarav**.
3. Total transactions generated: **2**. No loops, no confusion.

---

## 🖼️ Screenshots

<img width="1047" height="481" alt="Screenshot 2026-12-26 143453" src="https://github.com/user-attachments/assets/abac96d0-e1d2-490e-907c-a0ac10f2702e" />
<img width="1037" height="507" alt="Screenshot 2026-12-26 143507" src="https://github.com/user-attachments/assets/165e31c4-ab87-4db8-abb7-d56055cee87d" />
<img width="1061" height="536" alt="Screenshot 2026-12-26 143520" src="https://github.com/user-attachments/assets/693a7d05-c51e-4b43-8ae6-68a746536bf9" />

---

## 🔒 Security, Privacy & Local Storage

HISAAB stores data directly in standard JSON formats inside browser cookies and storage caches.
- **Privacy First**: There are absolutely no network calls or analytical beacons tracking your transactions or squad names. Your data never leaves your machine.
- **Offline Reliability**: Because the static structure holds no server callbacks, you can run the application seamlessly in the middle of a remote trip or inside a basement room with zero cellular signal.
- **Data Longevity**: Modern browsers maintain `localStorage` indices unless the user explicitly clears their site caches or runs heavy cookie cleanup routines.

---

## 📁 License

MIT © 2026 — Free to use, modify, redistribute, and learn from.

---

<div align="center">

**Built with ❤️ using HTML · CSS · Vanilla JS**

*Found a bug or have a feature suggestion? Pull requests and issues are welcome!*

</div>
