# RPC Commands

*Generated from the node's own help on `main` (13 December 2026): 78 O commands. The node is the reference:*

```bash
build/bin/bitcoin-cli -regtest help                 # every command
build/bin/bitcoin-cli -regtest help <command>       # arguments, result, examples
```

The node also offers the commands inherited from Bitcoin Core (wallet, blocks, network, raw transactions); they are not listed here.

## Read this before trusting an answer

A command being listed means it is registered, not that what it reports is real. Known cases:

- **Users exist only on a test network** started with an identity provider key (`-otestidentityprovider`, see [Installation](Installation)). Without one, the commands that count users, invitations and measurements answer zero or refuse.
- **`createinvites` and `checkandcreateinvitations` create nothing that reaches the chain**, and the reward commands answer empty lists: the invitations are drawn by every block, and no measurement is paid yet ([#16](https://github.com/cno127/o-blockchain/issues/16)).
- **A measurement submitted is stored as validated at once** ([#19](https://github.com/cno127/o-blockchain/issues/19)). It must be signed by the invited user, and a validation by its validator: the submit commands sign with the wallet's key. A price or a rate is given in millionths, as a whole number (1.50 is `1500000`), at most one billion units; an exchange rate is given from the O currency into its fiat currency (`"OUSD" "USD"`), the only pair an invitation covers; a proof or the notes of a validation are at most 500 bytes.
- **`exchangecurrency` always fails** ([#21](https://github.com/cno127/o-blockchain/issues/21)). `getcrossocurrencyrate` gives the ratio of two measured water prices; it needs both to be measured.
- **Stabilization totals are zero** on a node where no currency was unstable for 24 hours of block time. A mint has been produced in unit tests only.
- **Amounts**: the unit is 100 per O, but several commands still read or show amounts on the scale inherited from Bitcoin ([#22](https://github.com/cno127/o-blockchain/issues/22)).
- There is no command to send an invitation (`submitinvitetx` was removed in December 2026): nobody invites, every block carries the invitations it draws, in its reward transaction (read them with `getblock <hash> 2`).
- `submitwaterpricetx` takes the price paid and the container it was paid for (`container_quantity`, `container_unit`; one liter when not given). It accepts one container of 0.9 to 1.1 liters, needs an invitation that has not served and is answered in time (24 hours with a link as proof, 72 hours with a picture and a place), and answers the container in liters (`container_liters`) and the price per liter. A fluid ounce, pint, quart or gallon must name its system (`US fl oz`, `UK fl oz`): the two are not the same size.
- The three measurement commands (`submitwaterpricetx`, `submitexchangeratetx`, `submitvalidationtx`) take the public key to sign with as their last argument. Without it they sign with a new key and the measurement is refused.
- `recalculatecurrencystability` answers an error: the stability status is recomputed block by block.
- Two commands are written in the source and not registered, so the node does not know them: `doescountryrequirekyc`, `getallowedverificationmethods`.
- Removed in December 2026: `initializeexchangerates`, `updatecoinsupply`, `updateusercount` (they changed monetary state on one node only) and `getstabilizationintegrationstatus` (it answered "fully integrated" whatever the state).

`listocurrencies` is an alias of `listcurrencies`.

## Currencies

| Command | What the node says it does |
|---|---|
| `getcurrency "symbol_or_id"` | Get detailed information about a specific currency. |
| `listcurrencies ( "category" )` | List all registered currencies in the O blockchain system. |
| `registercurrency id "symbol" "name" decimals is_fiat ( "issuer_address" )` | Register a new currency in the O blockchain system (requires special permissions). |

## O messages and mining (listed by the node under Blockchain)

| Command | What the node says it does |
|---|---|
| `getbusinessminerstats "pubkey_hash"` | Get statistics for a specific business miner. |
| `getbusinessratio ( height )` | Get the current business miner participation ratio. |
| `getpowpobstats` | Get overall PoW/PoB consensus statistics. |
| `isbusinessminer "pubkey_hash" ( height )` | Check if a public key qualifies as a business miner. |
| `listqualifiedbusinessminers ( height )` | List all qualified business miners. |
| `submitexchangeratetx "from_currency" "to_currency" "exchange_rate" "invite_id" "proof_data" ( "measurer_pubkey" )` | Create an EXCHANGE_RATE blockchain transaction. |
| `submituserverificationtx "user_id" "identity_provider" "country_code" "birth_currency" "verification_data" "provider_signature" ( expiration "o_pubkey" "timestamp" )` | Create a USER_VERIFY blockchain transaction. |
| `submitvalidationtx "measurement_id" "measurement_type" ( validation_result "validation_notes" "validator_pubkey" )` | Create a MEASUREMENT_VALIDATION blockchain transaction. |
| `submitwaterpricetx "currency_code" "price" "invite_id" "proof_type" "proof_data" ( "measurer_pubkey" "container_quantity" "container_unit" )` | Create a WATER_PRICE blockchain transaction. |

## User verification

| Command | What the node says it does |
|---|---|
| `getrecommendedverificationmethod "country_code"` | Get the recommended verification method for a specific country. |

## Measurements and invitations

| Command | What the node says it does |
|---|---|
| `calculatedailyaverages ( height )` | Calculate and store daily averages for all currencies at current block height. |
| `checkandcreateinvitations` | Check and create invitations automatically based on measurement targets. |
| `checkmeasurementreadiness "type" ( "currency" )` | Check if measurement invitations can be created for a specific type and currency. |
| `createinvites count "type" ( "currency" )` | Create measurement invitations for users. |
| `getactiveinvites` | Get all active measurement invitations across all users. |
| `getaverageexchangeratewithconfidence "from_currency" "to_currency" ( days )` | Get average exchange rate with confidence information. |
| `getaveragewaterprice "currency" ( days )` | Get average water price for a currency over a time period. |
| `getaveragewaterpricewithconfidence "currency" ( days )` | Get average water price with confidence information. |
| `getdailyaverageexchangerate "o_currency" "date"` | Get daily average exchange rate for an O currency to its corresponding fiat currency. |
| `getdailyaverages "currency" "start_date" "end_date"` | Get daily averages for a currency in a date range. |
| `getdailyaveragewaterprice "currency" "date"` | Get daily average water price for a specific currency and date. |
| `getdailyaveragewithconfidence "currency" ( "date" )` | Get daily average with confidence information. |
| `getdynamicmeasurementtarget "type" "currency"` | Get dynamic measurement target for a specific type and currency. |
| `getgaussianrange "type" "currency"` | Get Gaussian acceptance range for a currency. |
| `getmeasurementgap "type" "currency"` | Get measurement gap for a specific currency and type. |
| `getmeasurementstatistics` | Get overall measurement system statistics. |
| `getmeasurementtargetstatistics` | Get measurement target statistics for all currencies. |
| `getmeasurementvolatility "type" "currency" ( days )` | Get volatility information for measurements. |
| `monitormeasurementtargets` | Monitor measurement targets for all currencies. |
| `recalculatecurrencystability ( height )` | No longer available: the currency stability status is recomputed when a block joins the chain, from the measurements of the 7 days that end at the block's time. |
| `submitexchangeratewithvalidation "from_currency" "to_currency" exchange_rate "source_type" ( "source_url" "location" "image_hash" timestamp )` | Submit exchange rate measurement with automated validation. |
| `submiturl "url" "type" "currency"` | Submit a URL for automated bot data collection. |
| `submitwaterpricewithvalidation "currency" price "source_type" ( "source_url" "location" "image_hash" timestamp )` | Submit water price measurement with automated validation. |

## Measurement readiness

| Command | What the node says it does |
|---|---|
| `getfullyreadycurrencies` | Get list of O currencies fully ready for all measurements. |
| `getreadinessstatistics` | Get overall readiness statistics for all O currencies. |
| `getreadinessstatus "o_currency"` | Get detailed readiness status for an O currency. |
| `getreadyforexchangerate` | Get list of O currencies ready for exchange rate measurements. |
| `getreadyforwaterprice` | Get list of O currencies ready for water price measurements. |

## Measurement rewards

| Command | What the node says it does |
|---|---|
| `calculatemeasurementrewards ( height )` | Calculate measurement rewards for current block. |
| `getmeasurementrewardstats` | Get measurement reward statistics. |
| `getpendingmeasurementrewards` | Get pending measurement rewards. |

## Exchange rates: status

| Command | What the node says it does |
|---|---|
| `detectcurrencydisappearance "o_currency" "fiat_currency"` | Detect if a currency is disappearing based on progressive decrease in measurements. |
| `getexchangeratestatistics` | Get exchange rate initialization statistics. |
| `getexchangeratestatus "o_currency" "fiat_currency"` | Get exchange rate status for a specific O currency and fiat currency pair. |
| `getmeasurementtrend "o_currency" "fiat_currency"` | Get measurement trend for a currency pair. |
| `getminimummeasurementsthreshold` | Get the minimum number of measurements required before switching from theoretical to measured exchange rates. |

## Currency exchange

| Command | What the node says it does |
|---|---|
| `estimateexchange "from_currency" "to_currency" amount` | Estimate the result of a currency exchange without executing it. |
| `exchangecurrency "from_currency" "to_currency" amount "to_address" ( "memo" )` | Exchange one O fiat currency for another using blockchain-defined rates. |
| `getcrossocurrencyrate "from_o_currency" "to_o_currency"` | Rate between two O currencies: the ratio of their measured water prices (1 from = to_water_price / from_water_price to). |
| `getexchangehistory ( "user_address" days )` | Get exchange history for a user or time range. |
| `getexchangerate "from_currency" "to_currency"` | Get current exchange rate between two O fiat currencies. |
| `getexchangestatistics` | Get currency exchange statistics. |
| `getsupportedpairs` | Get list of supported currency exchange pairs. |
| `validateexchangerate "from_currency" "to_currency" proposed_rate` | Validate if a proposed exchange rate is within acceptable deviation limits. |

## Stabilization: status

| Command | What the node says it does |
|---|---|
| `getstabilitystatus "currency"` | Get stability status for a currency. |
| `getstabilizationhistory "currency" ( start_height end_height )` | Get stabilization transaction history for a currency. |
| `getstabilizationstats` | Get overall stabilization mining statistics. |
| `gettotalcoinscreated "currency"` | Get total stabilization coins created for a currency. |
| `getunstablecurrencies` | Get list of all unstable currencies. |

## Stabilization: consensus

| Command | What the node says it does |
|---|---|
| `getstabilizationcoinstats` | Get stabilization coin database statistics. |
| `getstabilizationconsensushash "block_hash"` | Get the stabilization consensus hash for a block. |
| `getstabilizationconsensusstats` | Get stabilization consensus validation statistics. |
| `validatestabilizationblock "block_hash"` | Read the mint a block carries in its reward transaction and check its form. |

## Layer 2 prototype

Only on a node started with `-olayer2prototype=1` (test networks; refused on mainnet). Test credits, no link to Layer 1. See [Layer 2 Prototype](Layer-2-Prototype).

| Command | What the node says it does |
|---|---|
| `l2createpaymentrequest "payee" currency amount ( "reference" )` | For a merchant: note that `payee` expects `amount` of `currency`. |
| `l2getaccount "account"` | State of one Layer 2 account: its nonce (the number its next operation must carry) and what it holds. |
| `l2getbatch number` | The announcement of a batch this node holds (the maker made it, or a follower re-ran and applied it): the batch bytes with its number, the hash of the batch before it, the root before and the root after. |
| `l2getoperation "operation_id"` | What became of a submitted operation. |
| `l2getpaymentrequest "request_id"` | For a merchant: whether a payment request was paid, by which payment, in which batch. |
| `l2getpending` | The signed operations waiting on this node, in arrival order, as they were submitted. |
| `l2getstate` | The Layer 2 prototype instance of this node: its id, the number of batches applied and the root of its state. |
| `l2makebatch` | TEST COMMAND. The node's single batch maker turns the queue, in arrival order, into the next batch and applies it. |
| `l2receivebatch "announcement"` | On a follower: take the announcement of the next batch (l2getbatch of the batch maker, or of a follower that holds it). |
| `l2setrates [{"currency":n,"num":n,"den":n},...]` | TEST COMMAND. Give the rate table the following batches carry: for each currency, the value of one smallest unit in a common reference, as num / den. |
| `l2submit "operation"` | Hand a SIGNED operation to the node, for its next batch. |

---

*To regenerate this page: start a node, read `help`, then `help <command>` for each O command.*
