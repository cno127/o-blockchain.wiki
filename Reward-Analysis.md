# O Blockchain Mining Reward Analysis

<!-- status-2026-12 -->
> **Historical note, kept for the record.** It describes the project at an earlier date and is not maintained. For the current state see [Home](Home) and [Open Problems](Open-Problems).

## Current Reward Configuration

### O Blockchain Rewards (UPDATED - Final)
- **PoW Block Reward**: **2,800.00 OUSD per block** (constant, no halving) - **Matches Bitcoin annual rate**
- **PoB Block Reward**: **2,240.00 OUSD per block** (80% of PoW, constant)
- **Block Time**: 6-12 seconds (dynamic, average ~9 seconds)
- **Blocks per Hour**: 300-600 (average ~400)
- **Blocks per Day**: 7,200-14,400 (average ~9,600)
- **Blocks per Year**: ~3,504,000

### Current Reward Rates (PoW) - UPDATED
- **Per Block**: **500.00 O** (was 50.00 O)
- **Per Hour**: **200,000 O** (500 × 400 blocks, was 20,000 O)
- **Per Day**: **4,800,000 O** (500 × 9,600 blocks, was 480,000 O)
- **Per Year**: **1,752,000,000 O** (500 × 3,504,000 blocks, was 175,200,000 O)

**Assuming 1 OUSD = 1.5 USD (OUSD is O Blockchain's USD-pegged stablecoin):**
- **Per Block**: **$750** (500 OUSD × 1.5)
- **Per Hour**: **$300,000** (200,000 OUSD × 1.5)
- **Per Day**: **$7,200,000** (4,800,000 OUSD × 1.5)
- **Per Year**: **$2,628,000,000** (1,752,000,000 OUSD × 1.5)

---

## Bitcoin Comparison (as of December 2024)

### Bitcoin Rewards
- **Block Reward**: 3.125 BTC per block (after April 2024 halving)
- **Block Time**: 10 minutes (600 seconds)
- **Blocks per Hour**: 6
- **Blocks per Day**: 144
- **Blocks per Year**: 52,560

### Bitcoin Reward Rates
- **Per Block**: 3.125 BTC ≈ **$279,559** (at ~$89,459/BTC)
- **Per Hour**: ~$1,677,354 (6 blocks)
- **Per Day**: ~$40,256,496 (144 blocks)
- **Per Year**: ~$14,693,621,040 (52,560 blocks)

---

## Reward Comparison Analysis

### Per-Block Comparison (FINAL)
- **Bitcoin**: $279,559 per block (3.125 BTC)
- **O Blockchain (final)**: **$4,200 per block** (2,800 OUSD at 1 OUSD = 1.5 USD)
- **Ratio**: Bitcoin is **67× higher** per block (but O Blockchain has 400× more blocks/hour)

### Hourly Comparison (FINAL)
- **Bitcoin**: ~$1.68M per hour (6 blocks)
- **O Blockchain (final)**: **$1.68M per hour** (400 blocks × $4,200)
- **Ratio**: **EQUAL** - Same annual rate

### Daily Comparison (FINAL)
- **Bitcoin**: ~$40.3M per day (144 blocks)
- **O Blockchain (final)**: **$40.3M per day** (9,600 blocks × $4,200)
- **Ratio**: **EQUAL** - Same annual rate

### Annual Comparison (FINAL)
- **Bitcoin**: ~$14.7B per year (52,560 blocks × 3.125 BTC × ~$89,459/BTC)
- **O Blockchain (final)**: **$14.7B per year** (3,504,000 blocks × $4,200)
- **Ratio**: **EQUAL** - Matches Bitcoin's current annual rate
- **After next Bitcoin halving (~2028)**: O Blockchain will have **~2× Bitcoin's rate**

---

## Key Insights

1. **Per-block rewards are significantly lower**: O Blockchain's $50 per block is much lower than Bitcoin's $279,559 per block
2. **O Blockchain compensates with block frequency**: 400× more blocks per hour
3. **Overall reward rate is still lower**: O Blockchain pays 84× less per day/year
4. **Fixed rewards vs halving**: O Blockchain maintains constant rewards, while Bitcoin halves every 4 years

---

## Recommendation: Competitive Reward Levels

### Option 1: Match Bitcoin's Annual Reward Rate (Conservative)
To match Bitcoin's ~$14.7B annual reward rate:
- Required per block: $14,700,000,000 ÷ 3,504,000 blocks = **$4,194 per block**
- **Recommendation**: **4,200 O per block** (42.00 O at current scale, or 4,200 units)

### Option 2: Match Bitcoin's Per-Block Reward (Aggressive)
To match Bitcoin's $279,559 per block:
- **Recommendation**: **280,000 O per block** (2,800.00 O at current scale, or 280,000 units)
- Annual emission: $98.1B per year (much higher than Bitcoin)

### Option 3: Balanced Approach (Recommended)
A balance between attractiveness and sustainability:
- Target: **10-20% of Bitcoin's annual reward rate** for a new stablecoin
- **Recommendation**: **500-1,000 O per block** (5.00-10.00 O)
- Annual emission: $1.75B-$3.5B per year

**✅ IMPLEMENTED**: **2,800 OUSD per block (2,800.00 OUSD)**
- **Per Block**: 2,800 OUSD = **$4,200** (1 OUSD = 1.5 USD)
- **Per Hour**: 1,120,000 OUSD = **$1.68M**
- **Per Day**: 26,880,000 OUSD = **$40.3M**
- **Per Year**: 9,811,200,000 OUSD = **$14.7B**

This:
- **Matches Bitcoin's current annual reward rate** (~$14.7B/year) ✅
- **Will exceed Bitcoin after next halving** (O Blockchain stays constant, Bitcoin halves) ✅
- **56× higher** than original 50 OUSD per block ✅
- **Fixed rewards** (no halving) for stablecoin economics ✅

---

## Additional Considerations

### PoW vs PoB Reward Split
Current split: PoW gets 50 O, PoB gets 40 O (80% of PoW)
- This maintains incentive for PoW miners while rewarding PoB business miners
- Consider maintaining this 80% ratio if rewards are increased

### Transaction Fees
- Current minimum fee: 0.10 O per transaction
- These add to miner rewards beyond block subsidy
- With higher transaction volume, fees become more significant

### Inflation Rate (for Stablecoin)
If O is pegged to USD (1 O = 1 USD):
- Current: 175.2M O/year = 0.175% of $100B market cap
- Recommended (500 O/block): 1.752B O/year = 1.75% of $100B market cap
- This is reasonable for a stablecoin with growing adoption

### Mining Difficulty Considerations
- O Blockchain has faster blocks (6-12s vs 10min)
- Lower per-block rewards are partially offset by frequency
- However, miners care about total revenue, not just per-block amount

---

## Proposed Changes

### Recommended Block Reward
**Increase from 50 O to 500 O per block** (10× increase)

**Rationale:**
1. Makes O Blockchain more attractive vs Bitcoin (still lower but competitive)
2. Maintains stablecoin economics (reasonable inflation rate)
3. Provides strong incentive for both PoW and PoB miners
4. Keeps rewards fixed (no halving) for predictable economics
5. More realistic for attracting serious mining operations

**PoW Block Reward**: 5000 units = **50.00 O per block**
**PoB Block Reward**: 4000 units = **40.00 O per block**

Wait - I see the current code uses units where 1 O = 100 units. So:
- Current: 5000 units = 50.00 O
- Recommended: 50000 units = 500.00 O

Actually, let me recalculate based on the code structure...

Looking at the code:
- `BLOCK_REWARD = 5000` where 1 O = 100 units
- So 5000 units = 50.00 O
- To get 500 O per block, we need: 500 × 100 = 50,000 units

### Updated Recommendation
- **PoW Block Reward**: 50,000 units = **500.00 O per block**
- **PoB Block Reward**: 40,000 units = **400.00 O per block** (80% of PoW)

