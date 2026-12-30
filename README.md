<!DOCTYPE html>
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

