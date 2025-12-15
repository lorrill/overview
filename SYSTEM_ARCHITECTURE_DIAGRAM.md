# Uniswap V3 Liquidity Management Agent - Complete System Architecture

## Full System Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         UNISWAP V3 LIQUIDITY MANAGEMENT AGENT                    │
│                                    (Main Agent)                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
            ┌───────▼────────┐              ┌───────▼────────┐
            │  Data Layer    │              │  Execution Layer│
            └───────┬────────┘              └───────┬────────┘
                    │                               │
    ┌───────────────┼───────────────┐               │
    │               │               │               │
┌───▼───┐    ┌──────▼──────┐  ┌────▼─────┐  ┌─────▼──────┐
│Block- │    │  Uniswap    │  │   Pool   │  │ Transaction│
│chain  │───▶│  Fetcher    │──▶│  Data   │  │  Executor  │
│Fetcher│    │             │  │ Storage  │  │            │
└───────┘    └─────────────┘  └──────────┘  └─────┬──────┘
                                                   │
                    ┌─────────────────────────────┼─────────────────────────────┐
                    │                             │                             │
            ┌───────▼──────┐              ┌───────▼──────┐              ┌───────▼──────┐
            │ Transaction  │              │ Transaction  │              │   Wallet     │
            │  Builder     │              │  Monitor     │              │  Manager     │
            └──────────────┘              └──────────────┘              └──────────────┘
                    │
            ┌───────▼──────┐
            │   Nonce      │
            │  Manager     │
            └──────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                            DECISION & LOGIC LAYER                                │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────▼────────┐      ┌───────▼────────┐
│  Enhanced      │      │  Simple        │
│  Decision      │      │  Decision      │
│  Logic         │      │  Logic         │
│                │      │  (Legacy)      │
└───────┬────────┘      └────────────────┘
        │
        ├─── Multi-factor Analysis
        ├─── Confidence Scoring
        ├─── Decision History
        └─── Decision Analytics

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          POSITION TRACKING LAYER                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────▼────────┐      ┌───────▼────────┐
│  Enhanced      │      │  Basic         │
│  Position      │      │  Position      │
│  Tracker       │      │  Tracker       │
│                │      │  (Legacy)      │
└───────┬────────┘      └────────────────┘
        │
        ├─── P&L Calculation
        ├─── ROI Tracking
        ├─── Impermanent Loss
        ├─── Fee Collection Tracking
        ├─── Position Health Scoring
        └─── Value History

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          RISK MANAGEMENT LAYER                                   │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
            ┌───────▼───────┐
            │   Risk        │
            │  Manager      │
            └───────┬───────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
┌───────▼───┐  ┌────▼────┐  ┌──▼──────┐
│ Position  │  │  Loss   │  │Operational│
│  Limits   │  │ Limits  │  │  Limits   │
└───────────┘  └─────────┘  └──────────┘
        │           │           │
        └───────────┼───────────┘
                    │
            ┌───────▼───────┐
            │ Comprehensive│
            │  Risk Check   │
            └───────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          MONITORING & ALERTING LAYER                             │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
┌───────▼───┐  ┌────▼────┐  ┌──▼──────┐
│   Alert   │  │   CLI   │  │ Structured│
│  System   │  │Dashboard│  │  Logger  │
└─────┬─────┘  └─────────┘  └────┬────┘
      │                           │
      ├─── Price Movement         ├─── Console Logging
      ├─── Loss Thresholds        ├─── File Logging
      ├─── Transaction Failures   ├─── Error Logging
      ├─── Risk Level Changes     ├─── Performance Logging
      ├─── Gas Price Alerts       ├─── Decision Logging
      └─── Network Health         └─── Cycle Logging

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          PERFORMANCE & ANALYTICS LAYER                           │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
┌───────▼───┐  ┌────▼────┐  ┌──▼──────┐
│Performance│  │ Report  │  │  Export │
│  Metrics  │  │Generator│  │ Functions│
│ Collector │  └─────────┘  └─────────┘
└─────┬─────┘
      │
      ├─── Cycle Metrics
      ├─── Decision Metrics
      ├─── Transaction Metrics
      ├─── Statistical Analysis
      └─── Time-series Data

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          BACKTESTING FRAMEWORK (Phase 6)                         │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
┌───────▼───┐  ┌────▼────┐  ┌──▼──────┐
│Historical │  │Backtest │  │Backtest │
│   Data    │  │Simulator│  │Analyzer │
│  Loader   │  │         │  │         │
└─────┬─────┘  └────┬────┘  └────┬────┘
      │             │             │
      ├─── JSON     ├─── Cycle    ├─── Performance
      ├─── CSV      │   Simulation│   Metrics
      ├─── Synthetic│   ├─── Position├─── Risk Metrics
      └─── Save/Load│   │   Tracking│   ├─── Position
                    │   └─── Decision│   │   Analysis
                    │       Execution│   └─── Baseline
                    │               │       Comparison
                    └───────────────┴───────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          UTILITIES & HELPERS                                     │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
┌───────▼───┐  ┌────▼────┐  ┌──▼──────┐
│Exceptions │  │ Helpers │  │ Config  │
│           │  │         │  │ Settings│
└───────────┘  └────┬────┘  └─────────┘
                    │
                    ├─── Gas Price Formatting
                    ├─── Token Amount Conversion
                    ├─── Address Validation
                    ├─── Percentage Calculations
                    └─── Safe Division

┌─────────────────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL INTEGRATIONS                                   │
└─────────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
┌───────▼───┐  ┌────▼────┐  ┌──▼──────┐
│  Monad    │  │ Uniswap │  │  Smart  │
│  Network  │  │   V3    │  │Contracts│
│  (RPC)    │  │Factory  │  │         │
└───────────┘  └─────────┘  └─────────┘
      │             │             │
      ├─── Mainnet  ├─── Pool     ├─── LiquidityManager
      └─── Testnet │   Contracts │   Contract
                    └─── Position │   (Foundry)
                          Manager │
                                  └─── Deployment Scripts
```

---

## Component Breakdown

### 1. Core Agent (`agent/agent.py`)
**Purpose**: Main orchestrator
- Coordinates all components
- Manages cycle execution
- Handles decision flow
- Integrates all systems

**Key Methods**:
- `run_cycle()` - Main execution loop
- `_collect_pool_data()` - Fetch pool data
- `_make_decision_for_position()` - Decision making
- `_execute_decision()` - Action execution
- `_perform_risk_check()` - Risk validation

---

### 2. Data Collection Layer

#### Blockchain Fetcher (`agent/data_collection/blockchain_fetcher.py`)
- Web3 connection management
- Network configuration
- RPC communication

#### Uniswap Fetcher (`agent/data_collection/uniswap_fetcher.py`)
- Pool data retrieval
- Price calculations
- Liquidity information
- Token pair discovery

#### Pool Data Storage (`agent/data_collection/data_storage.py`)
- Historical data storage
- Data caching
- Query interface

---

### 3. Execution Layer

#### Transaction Executor (`agent/execution/executor.py`)
- Transaction building
- Signing and sending
- Confirmation waiting
- Error handling

#### Transaction Builder (`agent/execution/transaction_builder.py`)
- Add liquidity transactions
- Remove liquidity transactions
- Collect fees transactions
- Gas estimation

#### Transaction Monitor (`agent/execution/transaction_monitor.py`)
- Transaction status tracking
- Confirmation waiting
- Status updates
- Timeout handling

#### Nonce Manager (`agent/execution/nonce_manager.py`)
- Nonce tracking
- Nonce management
- Failure handling

#### Wallet Manager (`agent/execution/wallet_manager.py`)
- Private key management
- Transaction signing
- Balance checking
- Address management

---

### 4. Decision Logic Layer

#### Enhanced Decision Logic (`agent/decision_logic.py`)
**Features**:
- Multi-factor analysis
- Weighted confidence scoring
- Decision history tracking
- Decision analytics
- Action recommendations

**Decision Factors**:
- Pool liquidity
- Pool health
- Price stability
- Risk assessment
- Historical performance

**Actions**:
- `ADD_LIQUIDITY`
- `REMOVE_LIQUIDITY`
- `COLLECT_FEES`
- `REBALANCE`
- `DO_NOTHING`

---

### 5. Position Tracking Layer

#### Enhanced Position Tracker (`agent/position_tracker.py`)
**Features**:
- Position management
- P&L calculation
- ROI tracking
- Impermanent loss calculation
- Fee collection tracking
- Position health scoring
- Value history

**Metrics Tracked**:
- Initial vs current value
- Net P&L
- ROI percentage
- Impermanent loss
- Fees collected
- Position age
- Health score

---

### 6. Risk Management Layer

#### Risk Manager (`agent/monitoring/risk_manager.py`)
**Features**:
- Position limits
- Loss limits
- Operational limits
- Comprehensive risk checks
- Risk level classification

**Limit Types**:
- Total TVL limits
- Per-pool TVL limits
- Per-position TVL limits
- Daily loss limits
- Stop-loss limits
- Impermanent loss limits
- Gas price limits
- Rebalance frequency limits

**Risk Levels**:
- `LOW`
- `MEDIUM`
- `HIGH`
- `CRITICAL`

---

### 7. Monitoring & Alerting Layer

#### Alert System (`agent/monitoring/alert_system.py`)
**Alert Types**:
- Price movement
- Position limits
- Loss thresholds
- Transaction failures
- High slippage
- Network health
- Gas price
- Risk level changes

**Severity Levels**:
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

#### CLI Dashboard (`agent/monitoring/dashboard.py`)
**Displays**:
- Agent status
- Position details
- Active alerts
- Performance metrics
- Risk summaries
- Gas usage

#### Structured Logger (`agent/monitoring/logger.py`)
**Log Types**:
- Console logging
- File logging
- Error logging
- Performance logging
- Decision logging
- Cycle logging

---

### 8. Performance & Analytics Layer

#### Performance Metrics Collector (`agent/monitoring/performance_metrics.py`)
**Metrics**:
- Cycle metrics (duration, decisions, actions, errors)
- Decision metrics (action, confidence, outcome)
- Transaction metrics (status, gas, duration)

**Features**:
- Statistical analysis
- Time-series data
- Export to JSON/CSV

#### Report Generator (`agent/monitoring/report_generator.py`)
**Report Types**:
- Performance reports (JSON)
- Summary reports (text)
- Export functionality

---

### 9. Backtesting Framework (Phase 6)

#### Historical Data Loader (`agent/backtesting/data_loader.py`)
**Features**:
- Load from JSON
- Load from CSV
- Generate synthetic data
- Save data

#### Backtest Simulator (`agent/backtesting/simulator.py`)
**Features**:
- Simulate agent behavior
- Track positions and capital
- Execute decisions (simulated)
- Record cycles

#### Backtest Analyzer (`agent/backtesting/analyzer.py`)
**Features**:
- Performance metrics calculation
- Risk metrics calculation
- Position analysis
- Baseline comparison
- Report generation

---

### 10. Utilities

#### Custom Exceptions (`agent/utils/exceptions.py`)
**Exception Hierarchy**:
- `AgentError` (base)
  - `TransactionError`
    - `InsufficientBalanceError`
    - `TransactionFailedError`
    - `GasEstimationError`
  - `PositionError`
    - `PositionNotFoundError`
  - `DataCollectionError`
    - `PoolNotFoundError`
  - `RiskCheckError`
    - `RiskLimitExceededError`

#### Helper Utilities (`agent/utils/helpers.py`)
**Functions**:
- `format_gas_price()` - Gas price formatting
- `calculate_gas_cost()` - Gas cost calculation
- `format_token_amount()` - Token amount formatting
- `parse_token_amount()` - Token amount parsing
- `format_address()` - Address formatting
- `validate_address()` - Address validation
- `calculate_percentage_change()` - Percentage calculations
- `safe_divide()` - Safe division
- `truncate_address()` - Address truncation
- `format_timestamp()` - Timestamp formatting

---

## Data Flow Diagram

```
┌─────────────┐
│  Mainnet    │
│   Pool      │
└──────┬──────┘
       │
       │ Pool Data
       ▼
┌─────────────┐
│  Uniswap    │
│  Fetcher    │
└──────┬──────┘
       │
       │ Formatted Pool Data
       ▼
┌─────────────┐
│   Agent     │
│  (run_cycle)│
└──────┬──────┘
       │
       ├─────────────────┐
       │                 │
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│  Decision   │   │  Position   │
│   Logic     │   │  Tracker    │
└──────┬──────┘   └──────┬──────┘
       │                 │
       │ Decision        │ Position P&L
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│   Risk      │   │  Decision   │
│  Manager    │   │  (with P&L) │
└──────┬──────┘   └──────┬──────┘
       │                 │
       │ Risk Check      │
       ▼                 │
┌─────────────┐         │
│ Risk Check  │         │
│  Result     │         │
└──────┬──────┘         │
       │                │
       │ Passed?        │
       ├───YES──────────┘
       │    │
       │    │ Execute Decision
       │    ▼
       │ ┌─────────────┐
       │ │ Transaction │
       │ │  Executor   │
       │ └──────┬──────┘
       │        │
       │        │ Transaction
       │        ▼
       │ ┌─────────────┐
       │ │  Mainnet    │
       │ │ Blockchain  │
       │ └─────────────┘
       │
       └───NO───▶ Block Action
                  │
                  ▼
            ┌─────────────┐
            │   Alert     │
            │   System    │
            └─────────────┘
```

---

## Testing Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    TEST SUITE (118 Tests)                    │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼──────┐   ┌────────▼────────┐  ┌───────▼──────┐
│  Unit Tests  │   │ Integration     │  │  Edge Cases  │
│              │   │  Tests          │  │              │
├──────────────┤   ├─────────────────┤  ├──────────────┤
│ Decision     │   │ Agent Workflow  │  │ Extreme      │
│ Logic (15)   │   │ Integration (6) │  │ Conditions   │
│              │   │                 │  │              │
│ Position     │   │ Component       │  │ Network      │
│ Tracker (13) │   │ Interactions    │  │ Failures     │
│              │   │                 │  │              │
│ Risk Manager │   │ Error           │  │ Invalid      │
│ (10)         │   │ Propagation (5) │  │ Inputs       │
│              │   │                 │  │              │
│ Alert System │   │                 │  │ Stress       │
│ (10)         │   │                 │  │ Tests        │
│              │   │                 │  │              │
│ Execution    │   │                 │  │              │
│ Engine (7)   │   │                 │  │              │
│              │   │                 │  │              │
│ Helpers (10) │   │                 │  │              │
│              │   │                 │  │              │
│ Errors (6)   │   │                 │  │              │
│              │   │                 │  │              │
│ Edge Cases   │   │                 │  │              │
│ (7)          │   │                 │  │              │
└──────────────┘   └─────────────────┘  └──────────────┘
```

---

## File Structure

```
MONAD/
├── agent/                          # Main agent code
│   ├── agent.py                    # Core agent orchestrator
│   ├── decision_logic.py           # Enhanced decision logic
│   ├── position_tracker.py         # Enhanced position tracker
│   │
│   ├── data_collection/            # Data collection layer
│   │   ├── blockchain_fetcher.py   # Web3 connection
│   │   ├── uniswap_fetcher.py      # Uniswap data fetching
│   │   └── data_storage.py         # Data storage
│   │
│   ├── execution/                  # Execution layer
│   │   ├── executor.py             # Transaction executor
│   │   ├── transaction_builder.py # Transaction building
│   │   ├── transaction_monitor.py  # Transaction monitoring
│   │   ├── nonce_manager.py        # Nonce management
│   │   └── wallet_manager.py       # Wallet management
│   │
│   ├── monitoring/                 # Monitoring layer
│   │   ├── risk_manager.py         # Risk management
│   │   ├── alert_system.py         # Alert system
│   │   ├── dashboard.py            # CLI dashboard
│   │   ├── logger.py               # Structured logging
│   │   ├── performance_metrics.py  # Performance tracking
│   │   └── report_generator.py     # Report generation
│   │
│   ├── backtesting/                # Backtesting (Phase 6)
│   │   ├── data_loader.py          # Historical data
│   │   ├── simulator.py            # Backtest simulation
│   │   └── analyzer.py             # Results analysis
│   │
│   └── utils/                      # Utilities
│       ├── exceptions.py            # Custom exceptions
│       └── helpers.py               # Helper functions
│
├── config/                         # Configuration
│   ├── settings.py                 # Main settings
│   └── mainnet_testing.py          # Mainnet testing config
│
├── contracts/                      # Smart contracts (Foundry)
│   ├── src/
│   │   └── LiquidityManager.sol    # Main contract
│   └── test/
│       └── LiquidityManager.t.sol  # Contract tests
│
├── scripts/                        # Utility scripts
│   ├── start_phase1_testing.py     # Phase 1 testing
│   ├── run_mainnet_test.py         # Mainnet testing
│   ├── run_backtest.py             # Backtesting
│   ├── monitor_agent.py            # Monitoring dashboard
│   └── [30+ other scripts]        # Various utilities
│
├── tests/                          # Test suite
│   ├── test_decision_logic_comprehensive.py
│   ├── test_position_tracker_comprehensive.py
│   ├── test_risk_manager_comprehensive.py
│   ├── test_alert_system_comprehensive.py
│   ├── test_execution_engine_comprehensive.py
│   ├── test_edge_cases.py
│   ├── test_agent_workflow_integration.py
│   ├── test_error_propagation.py
│   ├── test_backtesting.py
│   └── [5+ more test files]
│
├── docs/                           # Documentation
│   ├── SYSTEM_OVERVIEW.md          # System overview
│   ├── ARCHITECTURE_UPDATED.md     # Architecture docs
│   ├── API_REFERENCE.md            # API reference
│   ├── USAGE_EXAMPLES.md           # Usage examples
│   ├── MAINNET_TESTING_GUIDE.md    # Testing guide
│   ├── PHASE_6_*.md                # Phase 6 docs
│   └── [20+ more docs]
│
├── logs/                           # Log files
│   ├── uniswap_agent.log           # Main log
│   ├── uniswap_agent_errors.log   # Error log
│   └── uniswap_agent_performance.log # Performance log
│
├── reports/                        # Generated reports
│   └── report_*.json/txt           # Performance reports
│
└── exports/                        # Data exports
    └── *.json/csv                  # Exported data
```

---

## Component Interaction Flow

```
┌──────────────────────────────────────────────────────────────┐
│                    AGENT CYCLE FLOW                          │
└──────────────────────────────────────────────────────────────┘

1. START CYCLE
   │
   ├─▶ Collect Pool Data (UniswapFetcher)
   │   └─▶ Get pool info, liquidity, price
   │
   ├─▶ Update Position Tracking (PositionTracker)
   │   └─▶ Update position values, calculate P&L
   │
   ├─▶ Make Decisions (DecisionLogic)
   │   ├─▶ Analyze pool data
   │   ├─▶ Calculate confidence
   │   └─▶ Generate decision
   │
   ├─▶ Risk Check (RiskManager)
   │   ├─▶ Check position limits
   │   ├─▶ Check loss limits
   │   ├─▶ Check operational limits
   │   └─▶ Comprehensive risk assessment
   │
   ├─▶ Execute Decision (TransactionExecutor) [if enabled]
   │   ├─▶ Build transaction (TransactionBuilder)
   │   ├─▶ Check balance (WalletManager)
   │   ├─▶ Get nonce (NonceManager)
   │   ├─▶ Sign transaction (WalletManager)
   │   ├─▶ Send transaction
   │   └─▶ Monitor transaction (TransactionMonitor)
   │
   ├─▶ Record Metrics (PerformanceMetricsCollector)
   │   ├─▶ Cycle metrics
   │   ├─▶ Decision metrics
   │   └─▶ Transaction metrics
   │
   ├─▶ Log Activity (StructuredLogger)
   │   ├─▶ Cycle log
   │   ├─▶ Decision log
   │   └─▶ Performance log
   │
   ├─▶ Check Alerts (AlertSystem)
   │   └─▶ Trigger alerts if needed
   │
   └─▶ END CYCLE
```

---

## Key Features Summary

### ✅ Core Features
- Automated liquidity management
- Multi-factor decision making
- Position tracking and P&L
- Risk management
- Alert system
- Performance monitoring

### ✅ Advanced Features
- Enhanced decision logic with confidence scoring
- Impermanent loss calculation
- Position health scoring
- Comprehensive risk checks
- Structured logging
- Performance metrics
- Report generation

### ✅ Testing & Validation
- 118 comprehensive tests
- Backtesting framework
- Edge case testing
- Integration testing
- Mainnet testing (Phase 1 complete)

### ✅ Safety Features
- Conservative risk limits
- Emergency stop mechanism
- Manual approval mode
- Transaction size limits
- Gas price limits
- Stop-loss protection

---

## Technology Stack

- **Language**: Python 3.8+
- **Blockchain**: Web3.py
- **Network**: Monad Mainnet
- **DEX**: Uniswap V3
- **Smart Contracts**: Solidity (Foundry)
- **Testing**: pytest
- **Logging**: Python logging
- **Data Formats**: JSON, CSV

---

**Total Components**: 30+ major components  
**Python Source Files**: 31 core agent files  
**Test Files**: 15 test suites (118 tests, 100% passing)  
**Documentation Files**: 90 markdown files  
**Scripts**: 65 utility scripts  
**Configuration Files**: 2 config files  
**Total Project Files**: ~2000 files (including generated/cache files)
