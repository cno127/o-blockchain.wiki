# Automatic Invitation System

<!-- status-2026-12 -->
> **Design page, written in 2025.** It describes the intended design and has not been re-checked line by line against the code. Commands, file names and figures on it may no longer exist. Where it disagrees with [Home](Home) or [Open Problems](Open-Problems), those are right.
>
> **Against the code today:** an O message reaches the chain (signed by the wallet, relayed, mined, read by the other nodes), and since December 2026 the flow walks end to end on a test network that has its own identity provider. What this page describes beyond that is not coded: no measurement is paid and the number of invitations sent is a fixed setting ([#16](https://github.com/cno127/o-blockchain/issues/16)), and a measurement is stored as validated at once, a validator's answer never being read ([#19](https://github.com/cno127/o-blockchain/issues/19)). Coded since December 2026: every block draws its invitations, an invitation serves once, and a measurement must be signed by the invited user. See [Open Problems](Open-Problems), items A and B.

The O Blockchain uses an automatic invitation system to ensure continuous measurement coverage across all 142 supported currencies. Miners automatically create and include invitation transactions in blocks, distributing measurement responsibilities to verified users.

---

## Overview

**Purpose:** Maintain consistent, high-quality measurement data for water prices and exchange rates across all global currencies.

**Mechanism:** Every 10 blocks, miners check for measurement gaps and automatically create blockchain transactions inviting verified users to submit measurements.

**Coverage:** All 142 fiat currencies worldwide

---

## How It Works

### 1. **Gap Detection** (Every 10 Blocks)

```
Miner creates block at height % 10 == 0
  ↓
For each of 142 currencies:
  - Check if measurements needed
  - Calculate gap (target - current_measurements)
  - If gap > 0, create invitations
```

**Target Measurements:**
- **Normal operation:** 30 measurements per currency per day
- **Early stage:** Higher targets (50+) when historical data is scarce
- **Dynamic adjustment:** Based on volatility and currency importance

### 2. **Invitation Creation**

```cpp
// In src/node/miner.cpp (block creation)
if (nHeight % 10 == 0) {
    // Get all 142 supported currencies
    std::vector<std::string> currencies = 
        g_currency_exchange_manager.GetSupportedCurrencies();
    
    // For each currency
    for (const auto& currency : currencies) {
        if (NeedsMoreMeasurements(WATER_PRICE, currency)) {
            // Calculate gap
            int gap = GetMeasurementGap(WATER_PRICE, currency);
            int invite_count = std::min(gap, 10); // Max 10 per currency
            
            // Create invitation objects
            std::vector<MeasurementInvite> invites = 
                CreateInvites(invite_count, WATER_PRICE, currency);
            
            // Convert to blockchain transactions
            for (const auto& invite : invites) {
                CMeasurementInviteData tx_data;
                tx_data.invite_id = invite.invite_id;
                tx_data.invited_user = invite.invited_user;
                tx_data.measurement_type = 0x02; // WATER_PRICE
                tx_data.currency_code = currency;
                tx_data.created_at = GetTime();
                tx_data.expires_at = GetTime() + (7 * 24 * 3600);
                tx_data.block_height = nHeight;
                
                // Create MEASUREMENT_INVITE transaction
                CMutableTransaction mtx;
                mtx.vout.push_back(CTxOut(0, tx_data.ToScript()));
                
                // Add to block
                pblock->vtx.push_back(MakeTransactionRef(mtx));
            }
        }
    }
}
```

### 3. **User Selection**

**Criteria:**
- Must be verified (BrightID, KYC, or other identity provider)
- Randomly selected from verified user pool
- Preference for users in the currency's geographic region (future)

**Fairness:**
- Random selection prevents favoritism
- All verified users have equal opportunity
- Invitation distribution tracked to avoid overloading users

### 4. **Transaction Inclusion**

**Format:**
- **No inputs** (like stabilization transactions)
- **Single OP_RETURN output** with invitation data
- **Zero value** (data-only transaction)
- **No fees required** (miner decision to include)

**Validation:**
- All nodes validate invitation data
- Check invited user is verified
- Check expiration time is reasonable
- Store in `CMeasurementDB`

### 5. **User Notification**

**Query Active Invitations:**
```bash
bitcoin-cli getactiveinvites
```

**Returns:**
```json
[
  {
    "invite_id": "1a2b3c4d...",
    "invited_user": "02abcdef...",
    "measurement_type": "water_price",
    "currency": "USD",
    "created_at": 1735603200,
    "expires_at": 1736208000,
    "block_height": 850100,
    "is_used": false,
    "is_expired": false
  },
  {
    "invite_id": "5e6f7g8h...",
    "measurement_type": "exchange_rate",
    "currency": "EUR",
    ...
  }
]
```

---

## Rate Limiting

### Per Currency
- **Maximum:** 10 invitations per block per currency
- **Frequency:** Only every 10 blocks (~2 minutes)
- **Adaptive:** Creates only what's needed based on actual gap

### Total Per Block
- **Maximum:** 1,420 invitations (142 currencies × 10)
- **Typical:** 50-200 invitations (only currencies with gaps)
- **Early stage:** Higher numbers when building initial dataset

### Expiration
> **In the code since December 2026:** every block carries the invitations it draws from the eligible users, as outputs of the miner's reward transaction (not as separate transactions); an answer has 24 hours (online) or 72 hours (offline) from the block that carried the invitation, and an invitation serves once. See [Open Problems](Open-Problems), item A. The lines below are the 2025 design.

- **Default:** 7 days from creation
- **Configurable:** Can be adjusted based on network conditions
- **Automatic cleanup:** Expired invitations pruned from database

---

## Security Features

### 1. Prevents Spam
- **Requires valid invite_id** for measurement submission
- **Invitations expire** after N days
- **One-time use only** (marked as used after submission)
- **Blockchain consensus** on who is invited

### 2. Prevents Replay Attacks
- Each `invite_id` is unique (`uint256`)
- Invitations stored in blockchain permanently
- All nodes check if invitation already used
- Attempting to reuse invitation = transaction rejected

### 3. Sybil Resistance
- Only verified users receive invitations
- User verification via BrightID/KYC required
- Cannot create fake invitations (must be in blockchain)

### 4. Fair Distribution
- Random selection from verified user pool
- No favoritism or centralized control
- All users have equal opportunity to measure

---

## Invitation Lifecycle

```
1. Creation (Block N, where N % 10 == 0)
   ↓
   Miner detects gap for USD (need 5 more measurements)
   ↓
   Miner creates 5 MEASUREMENT_INVITE transactions
   ↓
   Transactions included in block N
   ↓
   
2. Propagation
   ↓
   Block N broadcast to all nodes
   ↓
   All nodes validate invitations
   ↓
   All nodes store in CMeasurementDB
   ↓
   
3. User Query
   ↓
   User checks: bitcoin-cli getactiveinvites
   ↓
   User sees invitation for USD water price
   ↓
   
4. Measurement Submission
   ↓
   User submits: submitwaterpricetx USD 150 1.0 L url invite_id
   ↓
   Transaction created with WATER_PRICE (0x02) data
   ↓
   
5. Validation
   ↓
   ProcessWaterPriceMeasurement() validates:
     - Invitation exists in blockchain
     - Invitation not expired
     - Invitation not already used
     - User matches invited_user
   ↓
   If valid:
     - Store measurement in database
     - Mark invitation as used
   ↓
   
6. Invitation Marked Used
   ↓
   Database updated: is_used = true
   ↓
   Future attempts to use same invite_id = rejected
```

---

## Database Storage

### Invitation Data
```cpp
struct MeasurementInvite {
    uint256 invite_id;              // Unique ID
    CPubKey invited_user;           // Who can use this
    MeasurementType type;           // WATER_PRICE or EXCHANGE_RATE
    std::string currency_code;      // USD, EUR, etc.
    int64_t created_at;             // Creation timestamp
    int64_t expires_at;             // Expiration timestamp
    int block_height;               // Block where created
    bool is_used;                   // Has been used?
    bool is_expired;                // Past expiration?
};
```

### Database Operations
```cpp
// Write invitation
g_measurement_db->WriteInvite(invite_id, invite);

// Read invitation
auto invite = g_measurement_db->ReadInvite(invite_id);

// Get user's invitations
auto invites = g_measurement_db->GetUserInvites(user_pubkey);

// Get all active invitations
auto active = g_measurement_db->GetActiveInvites();

// Mark as used
g_measurement_db->MarkInviteUsed(invite_id);
```

---

## Configuration

### Adjustable Parameters

```cpp
namespace Config {
    // Invitation expiration
    constexpr int INVITE_EXPIRATION_DAYS = 7;
    
    // Maximum invitations per currency per block
    constexpr int MAX_INVITES_PER_CURRENCY = 10;
    
    // Target measurements per day
    constexpr int DAILY_MEASUREMENT_TARGET = 30;
    
    // Early stage target (when data is scarce)
    constexpr int EARLY_STAGE_TARGET = 50;
    
    // Minimum measurements for significance
    constexpr int MIN_MEASUREMENTS_FOR_SIGNIFICANT_AVERAGE = 10;
}
```

---

## Monitoring & Statistics

### Check Invitation Statistics
```bash
bitcoin-cli getmeasurementstatistics

# Returns:
{
  "total_invites_sent": 15420,
  "active_invites": 1205,
  "used_invites": 14108,
  "expired_invites": 107,
  "invites_by_currency": {
    "USD": 235,
    "EUR": 198,
    ...
  }
}
```

### Check Currency Gaps
```bash
# Check if currency needs more measurements
bitcoin-cli getmeasurementgap "USD"

# Returns:
{
  "currency": "USD",
  "target": 30,
  "current": 25,
  "gap": 5,
  "needs_more": true
}
```

---

## Benefits

### 1. **Continuous Coverage**
- ✅ All 142 currencies monitored
- ✅ Automatic gap filling
- ✅ No manual intervention required
- ✅ Self-sustaining system

### 2. **Decentralized**
- ✅ No central authority creating invitations
- ✅ Miners automatically include invitations
- ✅ All nodes validate and store
- ✅ Perfect synchronization across network

### 3. **Secure**
- ✅ Spam prevention (invitation required)
- ✅ Replay attack prevention (one-time use)
- ✅ Sybil resistance (verified users only)
- ✅ Fair distribution (random selection)

### 4. **Scalable**
- ✅ Handles 142 currencies efficiently
- ✅ Adaptive to measurement needs
- ✅ Rate limiting prevents block bloat
- ✅ Database indexed for fast lookups

### 5. **Transparent**
- ✅ All invitations in blockchain
- ✅ Anyone can verify invitation legitimacy
- ✅ Audit trail of all invitations
- ✅ Public query via RPC

---

## Future Enhancements

### 1. Geographic Targeting
- Select users based on currency's primary geographic region
- Increase accuracy by matching user location to currency
- Example: Invite users in US for USD measurements

### 2. User Reputation
- Track measurement quality over time
- Prioritize invitations to reliable users
- Reduce invitations to users with low validation rates

### 3. Dynamic Expiration
- Adjust expiration time based on urgency
- Shorter expiration for high-priority currencies
- Longer expiration for stable, low-priority currencies

### 4. Invitation Bundles
- Allow users to receive multiple invitations at once
- Reduce transaction count
- More efficient for power users

### 5. System Signatures
- Add miner/system signature to invitations
- Additional security layer
- Verify invitation authenticity

---

## Related Pages

- [Measurement System](Measurement-System) - Overall measurement system
- [Transaction Types](Transaction-Types) - MEASUREMENT_INVITE transaction format
- [RPC Commands](RPC-Commands) - Invitation-related RPC commands
- [Architecture Overview](Architecture-Overview) - System architecture

---

**Last Updated:** November 2025  
**Status:** Working on single-node regtest — automatic invitations every 10 blocks for all 142 currencies. Stratified/objective-driven sampling from the design is not yet implemented (see [Open Problems](Open-Problems)).

