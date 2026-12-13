# Measurement System

<!-- status-2026-12 -->
> **Design page, written in 2025.** It describes the intended design and has not been re-checked line by line against the code. Commands, file names and figures on it may no longer exist. Where it disagrees with [Home](Home) or [Open Problems](Open-Problems), those are right.
>
> **Against the code today:** an O message reaches the chain (signed by the wallet, relayed, mined, read by the other nodes), and since December 2026 the flow walks end to end on a test network that has its own identity provider. What this page describes beyond that is not coded: no measurement is paid and the number of invitations sent is a fixed setting ([#16](https://github.com/cno127/o-blockchain/issues/16)), and a measurement is stored as validated at once, a validator's answer never being read ([#19](https://github.com/cno127/o-blockchain/issues/19)). Coded since December 2026: every block draws its invitations, an invitation serves once, and a measurement must be signed by the invited user. See [Open Problems](Open-Problems), items A and B.

The O Blockchain measurement system is a decentralized mechanism for collecting and validating water prices and exchange rates worldwide. This data is critical for maintaining the stability of O currencies and ensuring the 1:1 water peg.

---

## Overview

The measurement system operates through a blockchain-based consensus mechanism where:

1. **Users submit measurements** as blockchain transactions
2. **All nodes validate** and store measurements in a persistent database
3. **Averages are calculated** using Gaussian statistics (outlier removal)
4. **Stability is monitored** by comparing theoretical vs. actual exchange rates
5. **Invitations are automatically created** when measurement gaps are detected

---

## Key Components

### 1. Blockchain Transaction Types

**WATER_PRICE (0x02)**
- Stores water price measurements in local currency
- Includes: currency, price, volume, location, proof URL
- Validated against Gaussian range to prevent manipulation

**EXCHANGE_RATE (0x03)**
- Stores exchange rate between O currency and fiat currency
- Includes: from_currency, to_currency, rate, timestamp
- Used to detect currency stability/instability

**MEASUREMENT_VALIDATION (0x05)**
- Human validation of measurements by other verified users
- Increases measurement confidence and reliability
- Stored permanently in blockchain

**MEASUREMENT_INVITE (0x06)**
- Automatic invitations created by miners every 10 blocks
- Ensures continuous measurement coverage for all 142 currencies
- Prevents spam by requiring valid invite_id for submissions

### 2. Persistent Database Storage

**CMeasurementDB**
- Location: `~/.bitcoin/measurements/` (LevelDB)
- Stores: Water prices, exchange rates, invitations, validated URLs
- Indexed by: currency, timestamp, measurement ID
- Synced across all nodes via blockchain transactions

**Data Persistence:**
- All measurements stored permanently in blockchain
- Database provides fast queries for range-based lookups
- Survives node restarts (no RAM-only data)

### 3. Average Calculations

**Water Price Averages**
```cpp
GetAverageWaterPriceWithConfidence(currency, days)
  ↓
Query blockchain: GetWaterPricesInRange(currency, start_time, end_time)
  ↓
Extract prices from measurements
  ↓
Calculate Gaussian average (removes outliers beyond 3σ)
  ↓
Return: {value, count, std_deviation, confidence_level}
```

**Exchange Rate Averages**
```cpp
GetAverageExchangeRateWithConfidence(from_currency, to_currency, days)
  ↓
Query blockchain: GetExchangeRatesInRange(from, to, start_time, end_time)
  ↓
Extract rates from measurements
  ↓
Calculate Gaussian average
  ↓
Return: {value, count, std_deviation, confidence_level}
```

**Key Features:**
- ✅ 100% blockchain data (no RAM-only calculations)
- ✅ Gaussian averaging removes outliers (anti-manipulation)
- ✅ Confidence levels based on sample size
- ✅ Statistical significance thresholds

### 4. Stability Detection

**How Stability is Determined:**

1. **Get Water Price Average** (last 7 days from blockchain)
   - Example: Water in USD costs $1.50/liter on average

2. **Calculate Theoretical Exchange Rate**
   - For OUSD: theoretical rate = water price in USD
   - 1 OUSD should equal $1.50

3. **Get Actual Exchange Rate Average** (last 7 days from blockchain)
   - Example: OUSD → USD rate = $1.52

4. **Calculate Deviation**
   - Deviation = |actual - theoretical| / theoretical
   - Example: |1.52 - 1.50| / 1.50 = 1.33%

5. **Determine Status**
   - Deviation < 10% → STABLE ✅
   - Deviation ≥ 10% → UNSTABLE ⚠️

**Stability Recalculation:**
- Runs after daily average calculations
- Updates status for all 142 currencies
- Triggers stabilization mining if currency is unstable

### 5. Automatic Invitation System

**How It Works:**

Every 10 blocks, miners:
1. Check measurement gaps for all 142 currencies
2. Calculate: gap = target - current_measurements
3. Create up to 10 invitations per currency if gap > 0
4. Include invitation transactions in the block
5. All nodes validate and store invitations

**Invitation Structure:**
- `invite_id`: Unique identifier (prevents replay)
- `invited_user`: Verified user selected randomly
- `measurement_type`: WATER_PRICE or EXCHANGE_RATE
- `currency_code`: Currency to measure
- `expires_at`: Expiration timestamp (prevents stale invites)

**Rate Limiting:**
- Maximum 10 invitations per currency per block
- Only every 10 blocks (~2 minutes)
- Maximum 1,420 total invitations per block (142 currencies × 10)

**Query Active Invitations:**
```bash
bitcoin-cli getactiveinvites
```

---

## Measurement Submission Flow

### 1. User Receives Invitation

```bash
# Query your invitations
bitcoin-cli getactiveinvites

# Returns:
{
  "invite_id": "abc123...",
  "measurement_type": "water_price",
  "currency": "USD",
  "expires_at": 1735689600,
  "is_used": false
}
```

### 2. Submit Water Price Measurement

```bash
bitcoin-cli submitwaterpricetx \
  "USD" \               # Currency
  150 \                 # Price in cents (1.50 USD)
  1.0 \                 # Volume (1 liter)
  "L" \                 # Unit
  "https://..." \       # Proof URL
  "abc123..."           # Invite ID
```

### 3. Transaction Created

```
CMutableTransaction mtx:
  - OP_RETURN output with CWaterPriceMeasurementData
  - Signed by user
  - Broadcast to network
```

### 4. Block Validation

```
ProcessOTransactions()
  ↓
Extract WATER_PRICE (0x02) data
  ↓
ProcessWaterPriceMeasurement()
  ↓
Validate:
  - User is verified (BrightID/KYC)
  - Invitation is valid and not expired
  - Invitation matches user
  - Price is within Gaussian range (if historical data exists)
  - Currency is supported
  ↓
Store in CMeasurementDB
  ↓
Mark invitation as used (prevent replay)
```

### 5. Data Available to All Nodes

```
All nodes now have this measurement:
  - Can query it: GetWaterPricesInRange()
  - Included in averages
  - Used for stability detection
  - Persists forever in blockchain
```

---

## RPC Commands

### Measurement Submission (Blockchain Transactions)

```bash
# Submit water price measurement
bitcoin-cli submitwaterpricetx currency price volume unit proof_url invite_id

# Submit exchange rate measurement
bitcoin-cli submitexchangeratetx from_currency to_currency rate proof_url invite_id

# Submit human validation
bitcoin-cli submitvalidationtx measurement_id is_valid proof

# (2025 design) the command submitinvitetx was removed in December 2026: nobody invites, every block draws its invitations
```

### Query Measurements

```bash
# Get water price average
bitcoin-cli getaveragewaterpricewithconfidence currency [days]

# Get exchange rate average
bitcoin-cli getaverageexchangeratewithconfidence from_currency to_currency [days]

# Get daily average
bitcoin-cli getdailyaverage currency date

# Get active invitations
bitcoin-cli getactiveinvites

# Get measurement statistics
bitcoin-cli getmeasurementstatistics
```

### Administrative

```bash
# Recalculate currency stability
bitcoin-cli recalculatecurrencystability [height]

# Get stability status
bitcoin-cli getstabilizationstatus currency
```

---

## Data Structures

### WaterPriceMeasurement
```cpp
{
  uint256 measurement_id;           // Unique ID
  CPubKey submitter;                // Who measured
  std::string currency_code;        // USD, EUR, etc.
  int64_t price;                    // Price in smallest unit (cents)
  double volume;                    // Container volume
  std::string volume_unit;          // L, ml, fl oz
  int64_t price_per_liter;          // Normalized price
  std::string location;             // Geographic location
  std::string source_url;           // Proof URL
  std::string proof_image_hash;     // IPFS/SHA256 hash
  int64_t timestamp;                // Unix timestamp
  int block_height;                 // Block when submitted
  bool is_validated;                // Human validation status
  std::vector<CPubKey> validators;  // Who validated
}
```

### ExchangeRateMeasurement
```cpp
{
  uint256 measurement_id;
  CPubKey submitter;
  std::string from_currency;        // OUSD
  std::string to_currency;          // USD
  double exchange_rate;             // Rate
  std::string source_url;
  int64_t timestamp;
  int block_height;
  bool is_validated;
  std::vector<CPubKey> validators;
}
```

### MeasurementInvite
```cpp
{
  uint256 invite_id;
  CPubKey invited_user;
  MeasurementType type;             // WATER_PRICE or EXCHANGE_RATE
  std::string currency_code;
  int64_t created_at;
  int64_t expires_at;
  int block_height;
  bool is_used;
  bool is_expired;
}
```

---

## Security Features

### 1. Proof of Personhood
- Only verified users can submit measurements
- BrightID, KYC, or other identity providers
- Prevents Sybil attacks

### 2. Invitation System
- All measurements require valid invite_id
- Invitations expire after N days
- Invitations can only be used once
- Prevents spam and replay attacks

### 3. Gaussian Validation
- New measurements validated against historical average ± 3σ
- Outliers rejected automatically
- Prevents price manipulation

### 4. Human Validation
- Other users can validate measurements
- Increases confidence in data
- Stored in blockchain (MEASUREMENT_VALIDATION)

### 5. Blockchain Consensus
- All measurements stored permanently
- All nodes validate measurements
- No single point of failure
- Tamper-proof historical data

---

## Performance & Scalability

### Database Performance
- **LevelDB backend**: Fast reads/writes
- **Indexed queries**: Currency + timestamp lookups
- **Iteration**: O(n) full table scans when needed
- **Future optimization**: Secondary indices for faster range queries

### Block Size Impact
- **Water price tx**: ~200 bytes
- **Exchange rate tx**: ~180 bytes
- **Invitation tx**: ~150 bytes
- **Typical block**: 100-500 measurement transactions

### Coverage
- **142 currencies** supported
- **Target**: 30 measurements per currency per day
- **Maximum invitations**: 1,420 per block (every 10 blocks)
- **Adaptive**: Creates invitations only when gaps exist

---

## Statistics & Monitoring

### Measurement Count by Currency
```bash
bitcoin-cli getmeasurementstatistics
```

### Daily Averages
```bash
# Get specific date
bitcoin-cli getdailyaverage "USD" "2025-12-15"

# Returns:
{
  "currency": "USD",
  "date": "2025-12-15",
  "avg_water_price": 1.48,
  "measurement_count": 23,
  "std_deviation": 0.06,
  "confidence_level": "high_confidence",
  "is_statistically_significant": true,
  "is_stable": true
}
```

### Stability Status
```bash
bitcoin-cli getstabilizationstatus "OUSD"

# Returns:
{
  "currency": "OUSD",
  "status": "STABLE",
  "expected_water_price": 1.49,
  "observed_water_price": 1.49,
  "observed_exchange_rate": 1.50,
  "stability_ratio": 0.0067,
  "deviation_percent": 0.67,
  "last_check_height": 850000
}
```

---

## Related Pages

- [Architecture Overview](Architecture-Overview) - Full system design
- [Transaction Types](Transaction-Types) - Detailed transaction format
- [Stabilization System](Stabilization-System) - How stability is meant to be maintained
- [Currency Coverage](Currency-Coverage) - All 142 supported currencies
- [RPC Commands](RPC-Commands) - Complete RPC reference

---

**Last Updated:** November 2025  
**Status:** Working on single-node regtest — all data flows from the blockchain. See [Open Problems](Open-Problems) for what the full design still requires.

