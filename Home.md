<html><body>
<!--StartFragment--><html><head></head><body><h1>AmpyFin Wiki</h1>
<h2>Welcome to the AmpyFin Wiki!</h2>
<p>This space provides comprehensive documentation about the project, its current status, and future roadmap.</p>
<hr>
<h2>📌 Table of Contents</h2>
<ul>
<li><a href="#-project-overview">📖 Project Overview</a></li>
<li><a href="#-current-status">🚀 Current Status</a></li>
<li><a href="#-roadmap">🛣️ Roadmap</a></li>
<li><a href="#-architecture">⚙️ Architecture</a></li>
<li><a href="#-getting-started">📂 Getting Started</a></li>
<li><a href="#-faq">❓ FAQ</a></li>
<li><a href="#-contributing">🤝 Contributing</a></li>
<li><a href="#-troubleshooting">🔧 Troubleshooting</a></li>
</ul>
<hr>
<h2>📖 Project Overview</h2>
<p><strong>AmpyFin</strong> is an advanced AI-powered trading system designed to trade within the NASDAQ-100. It leverages machine learning and algorithmic trading strategies to make data-driven investment decisions.</p>
<h3>🎯 Mission</h3>
<p>The primary goals of AmpyFin as an open-source project are to:</p>
<ul>
<li><strong>Democratize Algorithmic Trading</strong> – Make proven trading frameworks available for everyone.</li>
<li><strong>Provide Transparency</strong> – Show how ML can be applied to financial markets with verifiable results.</li>
<li><strong>Fill a Gap</strong> – Contribute to open-source trading frameworks where few exist.</li>
<li><strong>Enable Collaboration</strong> – Create a platform for traders and developers to build and improve together.</li>
</ul>
<hr>
<h2>🚀 Current Status</h2>
<p><strong>AmpyFin is currently in Beta.</strong> Core functionality is working, but improvements are ongoing.</p>
<h3>✅ What Works</h3>
<ul>
<li>Data collection from <strong>yfinance</strong> and <strong>Financial Modeling Prep API</strong></li>
<li><strong>MongoDB</strong> integration for data storage</li>
<li><strong>Dynamic ranking system</strong> for trading strategies</li>
<li>Basic trading strategies (<strong>Mean Reversion, Momentum, Arbitrage</strong>)</li>
<li><strong>Training and testing modules</strong></li>
<li><strong>Integration with Alpaca</strong> for paper trading</li>
</ul>
<h3>🔄 What's Being Improved</h3>
<ul>
<li><strong>Performance optimization</strong> for faster backtesting</li>
<li><strong>Enhanced documentation</strong> and examples</li>
<li><strong>Additional trading strategies</strong></li>
<li><strong>User interface improvements</strong></li>
</ul>
<hr>
<h2>⚙️ Architecture</h2>
<p>AmpyFin follows a modular architecture designed for flexibility and extensibility.</p>
<h3>🔍 Core Components</h3>

Component | Description
-- | --
control.py | Configuration interface for trading parameters
trading_client.py | Executes trades based on algorithmic decisions
ranking_client.py | Evaluates and ranks trading strategies
TradeSim/main.py | Training and testing environment for strategies
strategies/* | Implementation of various trading algorithms
helper_files/* | Utility functions for client operations
utils/* | General utility functions for data processing


<h3>🔄 System Flow</h3>
<ol>
<li><strong>Data Collection</strong> – Gather historical and real-time market data.</li>
<li><strong>Strategy Evaluation</strong> – Assess trading strategies based on past performance.</li>
<li><strong>Dynamic Ranking</strong> – Rank and weight strategies according to performance.</li>
<li><strong>Trade Execution</strong> – Execute trades based on the top-ranked strategies.</li>
<li><strong>Performance Tracking</strong> – Log and analyze results for continuous improvement.</li>
</ol>
<hr>
<h2>📂 Getting Started</h2>
<h3>🔧 Prerequisites</h3>
<ul>
<li><strong>Python 3.8+</strong></li>
<li><strong>MongoDB</strong></li>
<li><strong>TA-Lib</strong></li>
</ul>
<h3>🚀 Quick Start</h3>
<p>1️⃣ <strong>Clone the repository</strong></p>
<pre><code class="language-bash">git clone https://github.com/yeonholee50/AmpyFin.git
cd AmpyFin
</code></pre>
<p>2️⃣ <strong>Install dependencies</strong></p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<p>3️⃣ <strong>Configure API keys</strong></p>
<ul>
<li>Create a <code>config.py</code> file with your API keys (refer to README for details).</li>
</ul>
<p>4️⃣ <strong>Run the setup script</strong></p>
<pre><code class="language-bash">python setup.py
</code></pre>
<p>5️⃣ <strong>Start the system</strong></p>
<pre><code class="language-bash">python ranking_client.py  # In one terminal
python trading_client.py  # In another terminal
</code></pre>
<p>For detailed instructions, refer to the <a>README</a>.</p>
<hr>
<h2>❓ FAQ</h2>
<h3>📌 Is AmpyFin suitable for beginners?</h3>
<p>While it's accessible, basic knowledge of Python and financial markets is recommended.</p>
<h3>📌 Can I use AmpyFin for live trading?</h3>
<p>Yes, but extensive paper trading is recommended before using real money.</p>
<h3>📌 How much money do I need to start?</h3>
<ul>
<li><strong>Paper trading</strong>: No real money required.</li>
<li><strong>Live trading</strong>: Alpaca requires a minimum deposit of 5x the maximum ticker cost.</li>
</ul>
<h3>📌 How do I add my own trading strategy?</h3>
<p>You can add custom strategies in the <code>strategies/</code> directory. See existing strategies for examples.</p>
<h3>📌 Does AmpyFin guarantee profits?</h3>
<p>No trading system can guarantee profits. AmpyFin provides a framework, but market risks exist.</p>
<hr>
<h2>🤝 Contributing</h2>
<p>We welcome contributions from the community! Here’s how you can help:</p>
<h3>📌 Ways to Contribute</h3>
<ul>
<li><strong>Code</strong> – Implement features, optimize performance, or fix bugs.</li>
<li><strong>Documentation</strong> – Improve or expand documentation.</li>
<li><strong>Testing</strong> – Help test and report issues.</li>
<li><strong>Ideas</strong> – Suggest new features or improvements.</li>
</ul>
<h3>📌 Contribution Process</h3>
<ol>
<li><strong>Fork the repository</strong></li>
<li><strong>Create a feature branch</strong></li>
</ol>
<pre><code class="language-bash">git checkout -b feature/amazing-feature
</code></pre>
<ol start="3">
<li><strong>Commit your changes</strong></li>
</ol>
<pre><code class="language-bash">git commit -m 'Add some amazing feature'
</code></pre>
<ol start="4">
<li><strong>Push to your branch</strong></li>
</ol>
<pre><code class="language-bash">git push origin feature/amazing-feature
</code></pre>
<ol start="5">
<li><strong>Open a Pull Request to the <code>test</code> branch</strong></li>
</ol>
<p>Ensure your code follows our coding standards and includes appropriate tests.</p>
<hr>
<h2>🔧 Troubleshooting</h2>
<h3>🔍 Common Issues</h3>
<h4>❌ MongoDB Connection Problems</h4>
<ul>
<li>Ensure MongoDB is running.</li>
<li>Check that your connection string in <code>config.py</code> is correct.</li>
<li>Verify network access settings in MongoDB Atlas.</li>
</ul>
<h4>❌ API Key Issues</h4>
<ul>
<li>Ensure API keys are correctly entered in <code>config.py</code>.</li>
<li>Check if any API keys have expired or reached usage limits.</li>
</ul>
<h4>❌ Installation Problems</h4>
<ul>
<li>For <strong>TA-Lib</strong> issues, refer to the <a href="https://github.com/TA-Lib/ta-lib-python">TA-Lib documentation</a>.</li>
<li>Ensure you're using <strong>Python 3.8+</strong>.</li>
</ul>
<h4>❌ Trading Errors</h4>
<ul>
<li>Check <code>system.log</code> and <code>rank_system.log</code> for error messages.</li>
<li>Verify your <strong>Alpaca</strong> account has sufficient funds for paper trading.</li>
</ul>
<p>For additional help, open an issue on <strong>GitHub</strong> with details about your problem.</p>
<hr>
<h3>🏆 AmpyFin’s End Goal</h3>
<p>AmpyFin aims to be a <strong>trusted, transparent ML trading platform</strong> where:</p>
<ul>
<li><strong>Retail investors &amp; developers</strong> can use ensemble learning with <strong>verifiable backtests &amp; logs</strong>.</li>
<li><strong>Institutions</strong> can utilize the model as a <strong>benchmark tool</strong> because it is <strong>transparent, has proven results, and is reliable</strong> for strategy evaluation.</li>
</ul>
<p>Let's <strong>build the future of ML-driven trading together! 🚀</strong></p></body></html><!--EndFragment-->
</body>
</html># AmpyFin Wiki

## Welcome to the AmpyFin Wiki!
This space provides comprehensive documentation about the project, its current status, and future roadmap.

---
## 📌 Table of Contents

- [[📖 Project Overview](https://github.com/yeonholee50/AmpyFin/wiki/_new#-project-overview)](#-project-overview)
- [[🚀 Current Status](https://github.com/yeonholee50/AmpyFin/wiki/_new#-current-status)](#-current-status)
- [[🛣️ Roadmap](https://github.com/yeonholee50/AmpyFin/wiki/_new#-roadmap)](#-roadmap)
- [[⚙️ Architecture](https://github.com/yeonholee50/AmpyFin/wiki/_new#-architecture)](#-architecture)
- [[📂 Getting Started](https://github.com/yeonholee50/AmpyFin/wiki/_new#-getting-started)](#-getting-started)
- [[❓ FAQ](https://github.com/yeonholee50/AmpyFin/wiki/_new#-faq)](#-faq)
- [[🤝 Contributing](https://github.com/yeonholee50/AmpyFin/wiki/_new#-contributing)](#-contributing)
- [[🔧 Troubleshooting](https://github.com/yeonholee50/AmpyFin/wiki/_new#-troubleshooting)](#-troubleshooting)

---
## 📖 Project Overview

**AmpyFin** is an advanced AI-powered trading system designed to trade within the NASDAQ-100. It leverages machine learning and algorithmic trading strategies to make data-driven investment decisions.

### 🎯 Mission
The primary goals of AmpyFin as an open-source project are to:

- **Democratize Algorithmic Trading** – Make proven trading frameworks available for everyone.
- **Provide Transparency** – Show how ML can be applied to financial markets with verifiable results.
- **Fill a Gap** – Contribute to open-source trading frameworks where few exist.
- **Enable Collaboration** – Create a platform for traders and developers to build and improve together.

---
## 🚀 Current Status

**AmpyFin is currently in Beta.** Core functionality is working, but improvements are ongoing.

### ✅ What Works
- Data collection from **yfinance** and **Financial Modeling Prep API**
- **MongoDB** integration for data storage
- **Dynamic ranking system** for trading strategies
- Basic trading strategies (**Mean Reversion, Momentum, Arbitrage**)
- **Training and testing modules**
- **Integration with Alpaca** for paper trading

### 🔄 What's Being Improved
- **Performance optimization** for faster backtesting
- **Enhanced documentation** and examples
- **Additional trading strategies**
- **User interface improvements**

---
## ⚙️ Architecture

AmpyFin follows a modular architecture designed for flexibility and extensibility.

### 🔍 Core Components

| Component | Description |
|-----------|-------------|
| `control.py` | Configuration interface for trading parameters |
| `trading_client.py` | Executes trades based on algorithmic decisions |
| `ranking_client.py` | Evaluates and ranks trading strategies |
| `TradeSim/main.py` | Training and testing environment for strategies |
| `strategies/*` | Implementation of various trading algorithms |
| `helper_files/*` | Utility functions for client operations |
| `utils/*` | General utility functions for data processing |

### 🔄 System Flow
1. **Data Collection** – Gather historical and real-time market data.
2. **Strategy Evaluation** – Assess trading strategies based on past performance.
3. **Dynamic Ranking** – Rank and weight strategies according to performance.
4. **Trade Execution** – Execute trades based on the top-ranked strategies.
5. **Performance Tracking** – Log and analyze results for continuous improvement.

---
## 📂 Getting Started

### 🔧 Prerequisites
- **Python 3.8+**
- **MongoDB**
- **TA-Lib**

### 🚀 Quick Start

1️⃣ **Clone the repository**
```bash
git clone https://github.com/yeonholee50/AmpyFin.git
cd AmpyFin
```

2️⃣ **Install dependencies**
```bash
pip install -r requirements.txt
```

3️⃣ **Configure API keys**
- Create a `config.py` file with your API keys (refer to README for details).

4️⃣ **Run the setup script**
```bash
python setup.py
```

5️⃣ **Start the system**
```bash
python ranking_client.py  # In one terminal
python trading_client.py  # In another terminal
```

For detailed instructions, refer to the [README](README.md).

---
## ❓ FAQ

### 📌 Is AmpyFin suitable for beginners?
While it's accessible, basic knowledge of Python and financial markets is recommended.

### 📌 Can I use AmpyFin for live trading?
Yes, but extensive paper trading is recommended before using real money.

### 📌 How much money do I need to start?
- **Paper trading**: No real money required.
- **Live trading**: Alpaca requires a minimum deposit of 5x the maximum ticker cost.

### 📌 How do I add my own trading strategy?
You can add custom strategies in the `strategies/` directory. See existing strategies for examples.

### 📌 Does AmpyFin guarantee profits?
No trading system can guarantee profits. AmpyFin provides a framework, but market risks exist.

---
## 🤝 Contributing

We welcome contributions from the community! Here’s how you can help:

### 📌 Ways to Contribute
- **Code** – Implement features, optimize performance, or fix bugs.
- **Documentation** – Improve or expand documentation.
- **Testing** – Help test and report issues.
- **Ideas** – Suggest new features or improvements.

### 📌 Contribution Process
1. **Fork the repository**
2. **Create a feature branch**
```bash
git checkout -b feature/amazing-feature
```
3. **Commit your changes**
```bash
git commit -m 'Add some amazing feature'
```
4. **Push to your branch**
```bash
git push origin feature/amazing-feature
```
5. **Open a Pull Request to the `test` branch**

Ensure your code follows our coding standards and includes appropriate tests.

---
## 🔧 Troubleshooting

### 🔍 Common Issues

#### ❌ MongoDB Connection Problems
- Ensure MongoDB is running.
- Check that your connection string in `config.py` is correct.
- Verify network access settings in MongoDB Atlas.

#### ❌ API Key Issues
- Ensure API keys are correctly entered in `config.py`.
- Check if any API keys have expired or reached usage limits.

#### ❌ Installation Problems
- For **TA-Lib** issues, refer to the [[TA-Lib documentation](https://github.com/TA-Lib/ta-lib-python)](https://github.com/TA-Lib/ta-lib-python).
- Ensure you're using **Python 3.8+**.

#### ❌ Trading Errors
- Check `system.log` and `rank_system.log` for error messages.
- Verify your **Alpaca** account has sufficient funds for paper trading.

For additional help, open an issue on **GitHub** with details about your problem.

---
### 🏆 AmpyFin’s End Goal
AmpyFin aims to be a **trusted, transparent ML trading platform** where:
- **Retail investors & developers** can use ensemble learning with **verifiable backtests & logs**.
- **Institutions** can utilize the model as a **benchmark tool** because it is **transparent, has proven results, and is reliable** for strategy evaluation.

Let's **build the future of ML-driven trading together! 🚀**