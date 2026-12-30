why<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NairaFlow — Personal Expense Manager</title>
  <link rel="stylesheet" href="style.css" />
  <!-- Chart.js CDN for Reports & Analytics -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js"></script>
</head>
<body>
  <div class="app-container">
    <!-- Sidebar Navigation -->
    <aside class="sidebar" id="sidebar">
      <div class="brand">
        <div class="brand-icon">₦</div>
        <div>
          <h1>NairaFlow</h1>
          <span>Expense Manager</span>
        </div>
      </div>

      <nav class="nav-menu">
        <button class="nav-item active" data-section="dashboard">
          <span class="nav-dot"></span> Dashboard
        </button>
        <button class="nav-item" data-section="transactions">
          <span class="nav-dot"></span> Transactions
        </button>
        <button class="nav-item" data-section="budget">
          <span class="nav-dot"></span> Budgets
        </button>
        <button class="nav-item" data-section="reports">
          <span class="nav-dot"></span> Reports & Analytics
        </button>
      </nav>

      <div class="sidebar-footer">
        <button class="btn btn-secondary btn-full" id="btnAddQuick">+ Add Transaction</button>
        <button class="btn btn-ghost btn-full" id="btnClearAll">Clear All Data</button>
      </div>
    </aside>

    <!-- Mobile Overlay -->
    <div class="sidebar-overlay" id="sidebarOverlay"></div>

    <!-- Main Content Area -->
    <main class="main-content">
      <!-- Top Header -->
      <header class="top-header">
        <div class="header-left">
          <button class="menu-toggle" id="menuToggle" aria-label="Toggle Menu">&#9776;</button>
          <div>
            <h2 id="pageTitle">Dashboard</h2>
            <p class="subtitle" id="currentDateLabel"></p>
          </div>
        </div>
        <div class="header-actions">
          <button class="btn btn-primary" id="btnOpenModal">+ New Transaction</button>
        </div>
      </header>

      <!-- Global Feedback Banner -->
      <div id="toast" class="toast" role="status" aria-live="polite"></div>

      <!-- SECTION 1: DASHBOARD -->
      <section id="section-dashboard" class="page-section active">
        <div class="summary-grid">
          <div class="card summary-card balance-card">
            <span class="card-label">Total Balance</span>
            <h3 class="card-value" id="dashBalance">₦0.00</h3>
            <span class="card-meta" id="dashNetMeta">Net cash flow</span>
          </div>
          <div class="card summary-card income-card">
            <span class="card-label">Total Income</span>
            <h3 class="card-value text-income" id="dashIncome">₦0.00</h3>
            <span class="card-meta" id="dashIncomeCount">0 entries</span>
          </div>
          <div class="card summary-card expense-card">
            <span class="card-label">Total Expenses</span>
            <h3 class="card-value text-expense" id="dashExpenses">₦0.00</h3>
            <span class="card-meta" id="dashExpenseCount">0 entries</span>
          </div>
        </div>

        <div class="dashboard-grid">
          <!-- Recent Transactions -->
          <div class="card">
            <div class="card-header">
              <h3>Recent Transactions</h3>
              <button class="btn-link" data-goto="transactions">View All &rarr;</button>
            </div>
            <div class="recent-list" id="recentTransactions"></div>
          </div>

          <!-- Quick Overview Chart -->
          <div class="card">
            <div class="card-header">
              <h3>Income vs Expenses</h3>
            </div>
            <div class="chart-container chart-sm">
              <canvas id="dashOverviewChart"></canvas>
            </div>
          </div>
        </div>

        <!-- Monthly Overall Budget Snapshot -->
        <div class="card budget-snapshot-card">
          <div class="card-header">
            <h3>Monthly Budget Snapshot</h3>
            <button class="btn-link" data-goto="budget">Manage Budgets &rarr;</button>
          </div>
          <div id="dashBudgetSnapshot"></div>
        </div>
      </section>

      <!-- SECTION 2: TRANSACTIONS -->
      <section id="section-transactions" class="page-section">
        <div class="card filter-card">
          <div class="filter-grid">
            <div class="form-group">
              <label for="searchInput">Search</label>
              <input type="text" id="searchInput" placeholder="Search description or category..." />
            </div>
            <div class="form-group">
              <label for="filterType">Type</label>
              <select id="filterType">
                <option value="all">All Types</option>
                <option value="income">Income</option>
                <option value="expense">Expense</option>
              </select>
            </div>
            <div class="form-group">
              <label for="filterCategory">Category</label>
              <select id="filterCategory">
                <option value="all">All Categories</option>
              </select>
            </div>
            <div class="form-group">
              <label for="filterDate">Month</label>
              <input type="month" id="filterDate" />
            </div>
            <div class="form-group filter-reset-wrap">
              <button class="btn btn-secondary" id="btnResetFilters">Reset Filters</button>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <h3>Transaction History <span class="badge" id="txCountBadge">0</span></h3>
            <div class="header-mini-actions">
              <button class="btn btn-ghost btn-sm" id="btnLoadSamples">Load Samples</button>
            </div>
          </div>
          <div class="table-responsive">
            <table class="data-table">
              <thead>
                <tr>
                  <th>Date</th>
                  <th>Description</th>
                  <th>Category</th>
                  <th>Type</th>
                  <th class="text-right">Amount (₦)</th>
                  <th class="text-center">Actions</th>
                </tr>
              </thead>
              <tbody id="transactionTableBody"></tbody>
            </table>
          </div>
          <div id="emptyTransactions" class="empty-state" style="display: none;">
            <p>No transactions match your current filters.</p>
          </div>
        </div>
      </section>

      <!-- SECTION 3: BUDGETS -->
      <section id="section-budget" class="page-section">
        <div class="card">
          <div class="card-header">
            <h3>Set Monthly Spending Limits</h3>
            <span class="card-meta" id="budgetMonthLabel"></span>
          </div>
          <form id="budgetForm" class="budget-form">
            <div class="form-group">
              <label for="budgetCategory">Category</label>
              <select id="budgetCategory" required>
                <option value="Overall">Overall Monthly Budget</option>
              </select>
            </div>
            <div class="form-group">
              <label for="budgetLimit">Monthly Limit (₦)</label>
              <input type="number" id="budgetLimit" min="1" step="0.01" placeholder="e.g. 150000" required />
            </div>
            <button type="submit" class="btn btn-primary">Save Limit</button>
          </form>
          <p class="form-error" id="budgetError"></p>
        </div>

        <div class="card">
          <div class="card-header">
            <h3>Budget Progress (Current Month)</h3>
          </div>
          <div id="budgetList" class="budget-list"></div>
        </div>
      </section>

      <!-- SECTION 4: REPORTS & ANALYTICS -->
      <section id="section-reports" class="page-section">
        <div class="reports-grid">
          <div class="card">
            <div class="card-header">
              <h3>Spending by Category</h3>
            </div>
            <div class="chart-container">
              <canvas id="categoryChart"></canvas>
            </div>
          </div>

          <div class="card">
            <div class="card-header">
              <h3>Income vs Expenses (Overall)</h3>
            </div>
            <div class="chart-container">
              <canvas id="incomeExpenseChart"></canvas>
            </div>
          </div>

          <div class="card card-span-2">
            <div class="card-header">
              <h3>Monthly Cash Flow Trend</h3>
            </div>
            <div class="chart-container">
              <canvas id="monthlyTrendChart"></canvas>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- Transaction Modal (Add / Edit) -->
  <div class="modal-backdrop" id="transactionModal">
    <div class="modal-content" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="modal-header">
        <h3 id="modalTitle">Add Transaction</h3>
        <button class="modal-close" id="btnCloseModal" aria-label="Close">&times;</button>
      </div>
      <form id="transactionForm" novalidate>
        <input type="hidden" id="txId" />

        <div class="form-row">
          <div class="form-group">
            <label for="txType">Transaction Type</label>
            <div class="type-toggle">
              <input type="radio" id="typeExpense" name="txType" value="expense" checked />
              <label for="typeExpense" class="toggle-btn toggle-expense">Expense</label>
              <input type="radio" id="typeIncome" name="txType" value="income" />
              <label for="typeIncome" class="toggle-btn toggle-income">Income</label>
            </div>
          </div>
        </div>

        <div class="form-row two-col">
          <div class="form-group">
            <label for="txAmount">Amount (₦)</label>
            <input type="number" id="txAmount" min="0.01" step="0.01" placeholder="0.00" required />
          </div>
          <div class="form-group">
            <label for="txDate">Date</label>
            <input type="date" id="txDate" required />
          </div>
        </div>

        <div class="form-group">
          <label for="txDescription">Description</label>
          <input type="text" id="txDescription" placeholder="e.g. Groceries, Transport, Salary..." maxlength="80" required />
        </div>

        <div class="form-group">
          <label for="txCategory">Category</label>
          <select id="txCategory" required></select>
        </div>

        <p class="form-error" id="txError"></p>

        <div class="modal-actions">
          <button type="button" class="btn btn-secondary" id="btnCancelModal">Cancel</button>
          <button type="submit" class="btn btn-primary" id="btnSaveTx">Save Transaction</button>
        </div>
      </form>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>

/* ================================
   THEME VARIABLES & RESET
================================ */
:root {
  --bg-main: #111315;
  --bg-sidebar: #16181b;
  --bg-card: #1c1f24;
  --bg-elevated: #24282f;
  --border-color: #2d323b;

  --text-primary: #f1f3f5;
  --text-secondary: #9aa0a6;
  --text-muted: #6c727a;

  --accent-income: #22c55e;
  --accent-income-bg: rgba(34, 197, 94, 0.12);
  --accent-expense: #ef4444;
  --accent-expense-bg: rgba(239, 68, 68, 0.12);
  --accent-primary: #3b82f6;
  --accent-primary-hover: #2563eb;
  --accent-warning: #f59e0b;

  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --shadow-card: 0 4px 20px rgba(0, 0, 0, 0.25);
  --transition: 0.2s ease;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
  background-color: var(--bg-main);
  color: var(--text-primary);
  line-height: 1.5;
  min-height: 100vh;
}

button, input, select {
  font-family: inherit;
  font-size: 0.95rem;
}

/* ================================
   APP LAYOUT
================================ */
.app-container {
  display: flex;
  min-height: 100vh;
}

/* Sidebar */
.sidebar {
  width: 260px;
  background-color: var(--bg-sidebar);
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  padding: 24px 16px;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  z-index: 100;
  transition: transform var(--transition);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 8px 24px;
  border-bottom: 1px solid var(--border-color);
  margin-bottom: 20px;
}

.brand-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: linear-gradient(135deg, #22c55e, #15803d);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.25rem;
}

.brand h1 {
  font-size: 1.15rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.brand span {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.nav-menu {
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 12px 14px;
  background: transparent;
  border: none;
  border-radius: var(--radius-sm);
  color: var(--text-secondary);
  text-align: left;
  cursor: pointer;
  transition: background var(--transition), color var(--transition);
}

.nav-item:hover {
  background-color: var(--bg-elevated);
  color: var(--text-primary);
}

.nav-item.active {
  background-color: rgba(34, 197, 94, 0.12);
  color: var(--accent-income);
  font-weight: 600;
}

.nav-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: currentColor;
  opacity: 0.6;
}

.nav-item.active .nav-dot {
  opacity: 1;
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
}

/* Main Content */
.main-content {
  margin-left: 260px;
  flex: 1;
  padding: 28px 32px;
  max-width: 1400px;
  width: 100%;
}

.top-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  gap: 16px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 14px;
}

.menu-toggle {
  display: none;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  padding: 8px 12px;
  border-radius: var(--radius-sm);
  cursor: pointer;
}

.top-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
}

.subtitle {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

/* Sections */
.page-section {
  display: none;
  animation: fadeIn 0.25s ease;
}

.page-section.active {
  display: block;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ================================
   CARDS & GRIDS
================================ */
.card {
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 20px;
  box-shadow: var(--shadow-card);
  margin-bottom: 20px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  gap: 12px;
}

.card-header h3 {
  font-size: 1.05rem;
  font-weight: 600;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-bottom: 20px;
}

.summary-card {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 0;
  transition: transform var(--transition), border-color var(--transition);
}

.summary-card:hover {
  transform: translateY(-2px);
  border-color: #3f4652;
}

.card-label {
  font-size: 0.85rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.card-value {
  font-size: 1.75rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.card-meta {
  font-size: 0.8rem;
  color: var(--text-muted);
}

.text-income { color: var(--accent-income); }
.text-expense { color: var(--accent-expense); }

.dashboard-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 20px;
}

.reports-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.card-span-2 {
  grid-column: span 2;
}

.chart-container {
  position: relative;
  height: 300px;
  width: 100%;
}

.chart-sm {
  height: 240px;
}

/* ================================
   BUTTONS
================================ */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 10px 16px;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  font-weight: 600;
  cursor: pointer;
  transition: background var(--transition), opacity var(--transition), transform var(--transition);
}

.btn:active {
  transform: scale(0.98);
}

.btn-full { width: 100%; }
.btn-sm { padding: 6px 12px; font-size: 0.85rem; }

.btn-primary {
  background-color: var(--accent-income);
  color: #0b1910;
}

.btn-primary:hover {
  background-color: #16a34a;
}

.btn-secondary {
  background-color: var(--bg-elevated);
  border-color: var(--border-color);
  color: var(--text-primary);
}

.btn-secondary:hover {
  background-color: #2f353f;
}

.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
  border-color: var(--border-color);
}

.btn-ghost:hover {
  color: var(--accent-expense);
  border-color: var(--accent-expense);
}

.btn-link {
  background: none;
  border: none;
  color: var(--accent-income);
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
}

.btn-link:hover {
  text-decoration: underline;
}

.action-btn {
  background: var(--bg-elevated);
  border: 1px solid var(--border-color);
  color: var(--text-secondary);
  padding: 5px 10px;
  border-radius: 6px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all var(--transition);
}

.action-btn.edit:hover {
  color: var(--text-primary);
  border-color: var(--text-secondary);
}

.action-btn.delete:hover {
  color: var(--accent-expense);
  border-color: var(--accent-expense);
  background: var(--accent-expense-bg);
}

/* ================================
   FORMS & FILTERS
================================ */
.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 14px;
}

.form-group label {
  font-size: 0.85rem;
  color: var(--text-secondary);
  font-weight: 500;
}

input[type="text"],
input[type="number"],
input[type="date"],
input[type="month"],
select {
  background-color: var(--bg-main);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  outline: none;
  transition: border-color var(--transition);
}

input:focus, select:focus {
  border-color: var(--accent-income);
}

.filter-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1.2fr 1.2fr auto;
  gap: 12px;
  align-items: end;
}

.filter-grid .form-group {
  margin-bottom: 0;
}

.budget-form {
  display: grid;
  grid-template-columns: 1.5fr 1fr auto;
  gap: 12px;
  align-items: end;
}

.budget-form .form-group {
  margin-bottom: 0;
}

.form-error {
  color: var(--accent-expense);
  font-size: 0.85rem;
  min-height: 18px;
  margin-top: 6px;
}

/* Radio Type Toggle */
.type-toggle {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.type-toggle input[type="radio"] {
  display: none;
}

.toggle-btn {
  text-align: center;
  padding: 10px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  background: var(--bg-main);
  color: var(--text-secondary);
  cursor: pointer;
  font-weight: 600;
  transition: all var(--transition);
}

#typeExpense:checked + .toggle-expense {
  background: var(--accent-expense-bg);
  border-color: var(--accent-expense);
  color: var(--accent-expense);
}

#typeIncome:checked + .toggle-income {
  background: var(--accent-income-bg);
  border-color: var(--accent-income);
  color: var(--accent-income);
}

/* ================================
   RECENT LIST & TABLE
================================ */
.recent-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.recent-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  border-radius: var(--radius-sm);
  background-color: var(--bg-main);
  border: 1px solid var(--border-color);
}

.recent-info h4 {
  font-size: 0.95rem;
  font-weight: 600;
}

.recent-info span {
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.recent-amount {
  font-weight: 700;
  font-size: 0.95rem;
}

.table-responsive {
  overflow-x: auto;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  min-width: 640px;
}

.data-table th,
.data-table td {
  padding: 12px 14px;
  text-align: left;
  border-bottom: 1px solid var(--border-color);
}

.data-table th {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--text-secondary);
}

.data-table tbody tr:hover {
  background-color: rgba(255, 255, 255, 0.02);
}

.text-right { text-align: right !important; }
.text-center { text-align: center !important; }

.badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 0.75rem;
  background-color: var(--bg-elevated);
  color: var(--text-secondary);
  margin-left: 6px;
}

.pill {
  display: inline-block;
  padding: 3px 10px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: capitalize;
}

.pill-income {
  background-color: var(--accent-income-bg);
  color: var(--accent-income);
}

.pill-expense {
  background-color: var(--accent-expense-bg);
  color: var(--accent-expense);
}

.empty-state {
  text-align: center;
  padding: 32px 16px;
  color: var(--text-muted);
}

/* ================================
   BUDGET PROGRESS BARS
================================ */
.budget-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.budget-item {
  background-color: var(--bg-main);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 14px 16px;
}

.budget-item-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  gap: 12px;
}

.budget-item-title {
  font-weight: 600;
  font-size: 0.95rem;
}

.budget-item-values {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.progress-track {
  width: 100%;
  height: 10px;
  background-color: var(--bg-elevated);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 6px;
}

.progress-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 0.35s ease;
}

.progress-ok { background-color: var(--accent-income); }
.progress-warn { background-color: var(--accent-warning); }
.progress-over { background-color: var(--accent-expense); }

.budget-status {
  display: flex;
  justify-content: space-between;
  font-size: 0.78rem;
  color: var(--text-muted);
}

/* ================================
   MODAL & TOAST
================================ */
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.65);
  display: none;
  align-items: center;
  justify-content: center;
  padding: 16px;
  z-index: 200;
}

.modal-backdrop.open {
  display: flex;
}

.modal-content {
  width: 100%;
  max-width: 480px;
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  padding: 24px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  animation: fadeIn 0.2s ease;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}

.modal-close {
  background: none;
  border: none;
  color: var(--text-secondary);
  font-size: 1.5rem;
  cursor: pointer;
}

.two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 8px;
}

.toast {
  position: fixed;
  bottom: 24px;
  right: 24px;
  background-color: var(--bg-elevated);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  padding: 12px 18px;
  border-radius: var(--radius-sm);
  box-shadow: var(--shadow-card);
  opacity: 0;
  pointer-events: none;
  transform: translateY(10px);
  transition: all 0.25s ease;
  z-index: 300;
}

.toast.show {
  opacity: 1;
  transform: translateY(0);
}

.toast.success { border-left: 4px solid var(--accent-income); }
.toast.error { border-left: 4px solid var(--accent-expense); }

/* Sidebar Overlay (Mobile) */
.sidebar-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 90;
}

/* ================================
   RESPONSIVE DESIGN
================================ */
@media (max-width: 1024px) {
  .summary-grid,
  .dashboard-grid,
  .reports-grid {
    grid-template-columns: 1fr;
  }

  .card-span-2 {
    grid-column: span 1;
  }

  .filter-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 768px) {
  .sidebar {
    transform: translateX(-100%);
  }

  .sidebar.open {
    transform: translateX(0);
  }

  .sidebar-overlay.open {
    display: block;
  }

  .menu-toggle {
    display: inline-flex;
  }

  .main-content {
    margin-left: 0;
    padding: 20px 16px;
  }

  .top-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .header-actions {
    width: 100%;
  }

  .header-actions .btn {
    width: 100%;
  }

  .filter-grid,
  .budget-form,
  .two-col {
    grid-template-columns: 1fr;
  }
}


