# 🔷 O Blockchain Transaction Types

<!-- status-2026-12 -->
> **Design page, written in 2025.** It describes the intended design and has not been re-checked line by line against the code. Commands, file names and figures on it may no longer exist. Where it disagrees with [Home](Home) or [Open Problems](Open-Problems), those are right.
>
> **Against the code today:** an O message travels in a data output that starts with `OBLK`. Since December 2026 the bytes written are the bytes read, the default relay size is 700 bytes so O messages are relayed, every public key carries an algorithm byte, and signatures are in DER. The class this page calls `CBrightIDUserDB` is now `CIdentityUserDB`. The payments the protocol makes itself (stabilization, invitation, reward) cannot be put in a block ([#16](https://github.com/cno127/o-blockchain/issues/16)).

## 📋 Overview

O Blockchain extends Bitcoin Core with **custom transaction types** stored in OP_RETURN outputs. This ensures **100% Bitcoin compatibility** while adding O-specific features like user verification, water price measurements, and exchange rate monitoring.

**All O data is stored in the blockchain and synchronized across all nodes automatically.**

---

## 🏗️ Transaction Structure

### **Standard Bitcoin Transaction + OP_RETURN Data**

```
Transaction
├── Version
├── Inputs[]
│   └── Input 0: User's address (pays fee)
├── Outputs[]
│   ├── Output 0: OP_RETURN (O data) ← NEW!
│   └── Output 1: Change (back to user)
├── Locktime
└── Witnesses[]
```

### **OP_RETURN Format**

```
┌─────────────────────────────────────────────┐
│        OP_RETURN Output (O Data)           │
├─────────────────────────────────────────────┤
│ OP_RETURN (1 byte)                          │
├─────────────────────────────────────────────┤
│ Prefix: "OBLK" (4 bytes) - O Blockchain ID │
├─────────────────────────────────────────────┤
│ Version: 0x01 (1 byte)                      │
├─────────────────────────────────────────────┤
│ Type: (1 byte)                              │
│   0x01 = USER_VERIFY                        │
│   0x02 = WATER_PRICE                        │
│   0x03 = EXCHANGE_RATE                      │
│   0x04 = BUSINESS_REGISTER                  │
│   0x05 = MEASUREMENT_VALIDATION             │
│   0x06 = MEASUREMENT_INVITE                 │
├─────────────────────────────────────────────┤
│ Data: Serialized payload (variable size)   │
│   - Format depends on Type                  │
│   - Contains all O-specific information     │
└─────────────────────────────────────────────┘
```

---

## 📦 Transaction Type Details

### **Type 1: USER_VERIFY (0x01) - Proof of Personhood**

**Purpose:** Store user identity verification in blockchain

**Data Structure:**
```cpp
{
  user_id: "0x1a2b3c4d..."           // Unique ID from provider
  identity_provider: "brightid"      // "brightid", "kyc_usa", "worldcoin"
  country_code: "USA"                // ISO 3166-1 alpha-3
  birth_currency: "OUSD"             // Birth currency for UBI - IMMUTABLE!
  verification_data: "{...JSON...}"  // Provider-specific proof
  provider_sig: [bytes]              // Provider's signature
  timestamp: 1730000000              // Unix timestamp
  expiration: 1761536000             // Expiration (0 = one year after the timestamp)
  o_pubkey: <CPubKey>                // User's O Blockchain address
  user_sig: [bytes]                  // User's signature
}
```

**Size:** ~400-600 bytes per verification

**Frequency:** Once per user (one-time verification)

**Why Critical:**
- **Birth currency determines UBI payments for LIFE**
- **Cannot be changed after verification**
- **All nodes must agree on who is verified**

**RPC Command:**
```bash
bitcoin-cli submituserverificationtx \
  "user_id" "provider" "country" "birth_currency" \
  "verification_data" "provider_sig" [expiration]
```

---

### **Type 2: WATER_PRICE (0x02) - Water Price Measurement**

**Purpose:** Store water price measurements for currency calibration

**Data Structure:**
```cpp
{
  currency_code: "USD"               // Currency being measured
  price: 1500000                     // Price * 1,000,000 (= $1.50)
  measurer: <CPubKey>                // Who measured
  timestamp: 1730000000              // When measured
  invite_id: <uint256>               // Measurement invitation ID
  proof_type: "url" or "gps_photo"   // Type of proof
  proof_data: "https://..." or "lat,lon,hash"  // Proof
  signature: [bytes]                 // Measurer's signature
}
```

**Size:** ~300-400 bytes per measurement

**Frequency:** ~50-200 measurements/day (distributed globally)

**Why Critical:**
- **Calibrates O currency values** (1 OUSD = price of 1L water in USD)
- **All nodes must agree on measurements**
- **Prevents spam via invitation system**

**RPC Command:**
```bash
bitcoin-cli submitwaterpricetx \
  "USD" 1500000 "invite_id" "url" "https://store.com/water"
```

---

### **Type 3: EXCHANGE_RATE (0x03) - Exchange Rate Measurement**

**Purpose:** Store actual O/fiat exchange rates for stability monitoring

**Data Structure:**
```cpp
{
  from_currency: "OUSD"              // O currency
  to_currency: "USD"                 // Fiat currency
  exchange_rate: 1500000             // Rate * 1,000,000 (= 1.50)
  measurer: <CPubKey>                // Who measured
  timestamp: 1730000000              // When measured
  invite_id: <uint256>               // Measurement invitation ID
  proof_data: "https://..."          // Exchange URL or proof
  signature: [bytes]                 // Measurer's signature
}
```

**Size:** ~250-350 bytes per measurement

**Frequency:** ~500 measurements/day (when exchanges exist)

**Why Critical:**
- **Detects currency stability** (compares to theoretical water price)
- **Triggers stabilization if deviation detected**
- **All nodes must agree on exchange rates**

**RPC Command:**
```bash
bitcoin-cli submitexchangeratetx \
  "OUSD" "USD" 1500000 "invite_id" "https://exchange.com/OUSD-USD"
```

---

### **Type 5: MEASUREMENT_VALIDATION (0x05) - Human Validation**

**Purpose:** Store human validations of water price and exchange rate measurements

**Data Structure:**
```cpp
{
  measurement_id: <uint256>          // ID of measurement being validated
  measurement_type: 0x02 or 0x03     // WATER_PRICE or EXCHANGE_RATE
  validator: <CPubKey>               // Who is validating
  validation_result: true/false      // Valid or invalid
  timestamp: 1730000000              // When validated
  validation_notes: "..."            // Optional notes
  signature: [bytes]                 // Validator's signature
}
```

**Size:** ~200-300 bytes per validation

**Frequency:** 3-10 validations per measurement

**Why Critical:**
- **Distributed trust** - Multiple humans verify each measurement
- **Higher confidence** - Validated measurements weighted more heavily
- **All nodes must agree** on which measurements are validated

**RPC Command:**
```bash
bitcoin-cli submitvalidationtx \
  "measurement_id" "water_price" true "Verified URL accessible"
```

---

### **Type 6: MEASUREMENT_INVITE (0x06) - Measurement Invitation**

**Purpose:** Store measurement invitations in blockchain (consensus on who measures what)

**Data Structure:**
```cpp
{
  invite_id: <uint256>               // Unique invitation ID
  invited_user: <CPubKey>            // Who is invited to measure
  measurement_type: 0x02 or 0x03     // WATER_PRICE or EXCHANGE_RATE
  currency_code: "USD"               // Optional: specific currency
  created_at: 1730000000             // When invitation was created
  expires_at: 1730604800             // When invitation expires (7 days)
  block_height: 12345                // Block height when created
  signature: [bytes]                 // System/miner signature
}
```

**Size:** ~150-250 bytes per invitation

**Frequency:** 50-200 invitations/day

**Why Critical:**
- **Prevents spam** - Can't submit measurements without valid invitation
- **Fair distribution** - Transparent, auditable invitation selection
- **All nodes must agree** on which invitations exist
- **Perfect sync** - New nodes rebuild invitation state from blockchain

**RPC Command:**
```bash
# the command submitinvitetx was removed in December 2026: nobody invites, every block draws its invitations.
# The message is carried by the outputs of a block's reward transaction: bitcoin-cli getblock <hash> 2
```

---

## 🔄 Data Flow

### **1. Transaction Creation**
```
User/Measurer
    ↓
Creates O transaction (via RPC)
    ↓
Signs with private key
    ↓
Broadcasts to network
    ↓
Enters mempool
```

### **2. Block Creation (Mining)**
```
Miner
    ↓
Selects transactions from mempool
    ├── Regular Bitcoin txs
    └── O-specific txs (USER_VERIFY, WATER_PRICE, etc.)
    ↓
Creates block
    ↓
Solves PoW/PoB puzzle
    ↓
Broadcasts block
```

### **3. Block Validation (All Nodes)**
```
Node receives new block
    ↓
Validates block header
    ↓
For each transaction:
    ├── Validate Bitcoin consensus rules ✅
    ├── Check if O transaction (OP_RETURN with "OBLK")
    └── If O transaction:
        ├── Extract O data from OP_RETURN
        ├── Validate O-specific rules
        ├── Store in appropriate database
        └── All nodes now have same data! ✅
```

---

## 📊 Storage Strategy

### **Blockchain (Source of Truth)**
- ✅ All O transactions stored permanently
- ✅ Immutable audit trail
- ✅ Perfect cross-node synchronization

### **LevelDB Databases (Fast Access)**
- ✅ Extracted from blockchain during block processing
- ✅ Indexed for fast queries
- ✅ Can be rebuilt from blockchain at any time

### **What's Stored Where:**

| Data Type | Blockchain | Database | Why |
|-----------|-----------|----------|-----|
| User Verifications | ✅ (OP_RETURN) | ✅ (CBrightIDUserDB) | Consensus + Fast lookup |
| Water Prices | ✅ (OP_RETURN) | ✅ (CMeasurementDB) | Consensus + Historical queries |
| Exchange Rates | ✅ (OP_RETURN) | ✅ (CMeasurementDB) | Consensus + Stability monitoring |
| Validations | ✅ (OP_RETURN) | ✅ (CMeasurementDB) | Consensus + Confidence scoring |
| Invitations | ✅ (OP_RETURN) | ✅ (CMeasurementDB) | Consensus + Spam prevention |
| Business Stats | ❌ | ✅ (CBusinessMinerDB) | Not consensus-critical |

---

## 🔒 Security & Validation

### **Multi-Layer Validation:**

**Layer 1: Bitcoin Consensus**
- ✅ Valid transaction structure
- ✅ Valid signatures
- ✅ Sufficient fees
- ✅ No double-spends

**Layer 2: O Data Structure**
- ✅ Valid OP_RETURN format
- ✅ Correct prefix ("OBLK")
- ✅ Valid version (0x01)
- ✅ Valid type (0x01-0x06)
- ✅ Deserializable payload

**Layer 3: O Business Logic**
- ✅ User is verified (for measurements)
- ✅ Invitation exists and is valid
- ✅ No duplicate verifications
- ✅ Measurement within reasonable range
- ✅ Validator hasn't already validated

**Layer 4: Signature Validation**
- ✅ Provider signature valid (for USER_VERIFY)
- ✅ User signature proves ownership of o_pubkey
- ✅ Measurer signature proves ownership

---

## ✅ Benefits of Blockchain Storage

### **1. Perfect Synchronization**
- All nodes extract same data from blockchain
- No more "Node A has data, Node B doesn't"
- New nodes sync by replaying blockchain

### **2. Consensus Enforcement**
- Invalid transactions rejected by all nodes
- No local-only data that causes disagreements
- Single source of truth

### **3. Historical Audit**
- Can prove when each user was verified
- Can prove who measured what and when
- Can prove who validated which measurements
- Complete compliance trail

### **4. Anti-Spam Protection**
- Can't submit measurements without blockchain invitation
- Can't claim false validations
- All actions require blockchain consensus

### **5. Data Persistence**
- Data survives node restarts
- Can rebuild databases from blockchain
- No data loss

---

## 📝 Example Transaction

### **Maria's User Verification (from Mexico)**

**Blockchain Transaction:**
```json
{
  "txid": "e3b0c44298fc1c14...",
  "version": 2,
  "vin": [{
    "txid": "previous_tx...",
    "vout": 0,
    "scriptSig": "Maria's signature"
  }],
  "vout": [{
    "value": 0,
    "scriptPubKey": "OP_RETURN 4f424c4b 01 01 <serialized_data>"
  }, {
    "value": 0.00001,
    "scriptPubKey": "Maria's change address"
  }]
}
```

**Decoded O Data:**
```cpp
CUserVerificationData {
  user_id: "0x1a2b3c4d5e6f7890",
  identity_provider: "brightid",
  country_code: "MEX",
  birth_currency: "OMXN",            // ← CRITICAL: Determines UBI forever!
  verification_data: '{"score":95,"connections":50}',
  provider_sig: [BrightID signature],
  timestamp: 1730000000,
  expiration: 1761536000,  // 1 year
  o_pubkey: <Maria's O address>,
  user_sig: [Maria's signature]
}
```

**Result in Database:**
```
Key: "brightid:0x1a2b3c4d5e6f7890"
Value: {
  status: VERIFIED,
  country: MEX,
  birth_currency: OMXN,              // ← Stored from transaction, immutable
  o_address: "maria_o_address",
  timestamp: 1730000000,
  expiration: 1761536000
}
```

**Maria can now:**
- ✅ Receive UBI (420 OMXN/week)
- ✅ Submit measurements
- ✅ Participate in O Blockchain

---

## 🎯 Why This Architecture?

### **Option A: Store in Blockchain** ✅ **CHOSEN**
**Pros:**
- ✅ Perfect synchronization across all nodes
- ✅ Immutable audit trail
- ✅ Leverages Bitcoin's proven P2P sync
- ✅ Simple architecture

**Cons:**
- ⚠️ Blockchain size grows (but manageable: ~50MB/year)
- ⚠️ OP_RETURN data is "unspendable" (by design)

### **Option B: Separate P2P Protocol** ❌ **REJECTED**
**Pros:**
- Smaller blockchain size

**Cons:**
- ❌ Complex implementation
- ❌ Additional sync protocol needed
- ❌ Risk of consensus failures
- ❌ Harder to audit

**Decision:** Store in blockchain for simplicity and reliability

---

## 📈 Blockchain Size Impact

### **Estimated Transaction Volumes:**

| Type | Frequency | Size | Daily | Annual |
|------|-----------|------|-------|--------|
| USER_VERIFY | Once per user | ~500 bytes | 10,000 | ~1.8 GB |
| WATER_PRICE | 50-200/day | ~350 bytes | 125 | ~16 MB |
| EXCHANGE_RATE | 500/day | ~300 bytes | 500 | ~55 MB |
| MEASUREMENT_VALIDATION | 500/day | ~250 bytes | 500 | ~46 MB |
| MEASUREMENT_INVITE | 150/day | ~200 bytes | 150 | ~11 MB |

**Total Annual:** ~2 GB/year (10 million new users + measurements)

**For Comparison:**
- Bitcoin Core: ~50-100 GB/year
- Ethereum: ~400-500 GB/year
- **O Blockchain:** ~2 GB/year extra (very reasonable!)

---

## 🔗 See Also

- [[Architecture-Overview]] - System architecture
- [[Database-Architecture]] - Persistent storage layer
- [[RPC-Commands]] - How to submit transactions
- [[Measurement-System-Overview]] - Measurement mechanics
- [[Scalability-Overview]] - Performance characteristics

---

**Last Updated:** November 2, 2025  
**Status:** Implemented; exercised on single-node regtest (multi-node/adversarial testing still open)

