# Verified Post-Clearing Reveal -- 2027-01-02 (`G2_POST_DA`)

- **Strategy:** `Engine7-D0_BASELINE-v1.0`
- **Committed SHA-256:** `331ff439c13589aaad43eed0f3b67dba4ab92c31f3670ed6f4083b105f9b8e63`
- **Recomputed SHA-256:** `331ff439c13589aaad43eed0f3b67dba4ab92c31f3670ed6f4083b105f9b8e63` (**MATCH VERIFIED**)
- **Secret Salt:** `ef51ec2a14a0b8941260c49a9bbc9588`
- **Revealed UTC:** `2027-01-02 09:40:05 UTC`
- **Round-Trip Fee:** `0.20 EUR/MWh`

| Slot | Pair | SP | Period (CET) | Side | Size (MWh) | Entry (EUR) | Exit (EUR) | Gross (EUR/M) | Net (EUR/M) | Net PnL (EUR) | Result |
|---:|---|---:|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | `IDA1-IDA2` | 71 | `H18Q3` | **BUY** | 21.43 | 44.68 | 40.41 | -4.27 | -4.47 | **-95.79** | LOSS |
| 2 | `IDA1-IDA2` | 68 | `H17Q4` | **BUY** | 21.43 | 36.58 | 36.58 | +0.00 | -0.20 | **-4.29** | LOSS |

**Gate Summary:** `2` trades | `42.86 MWh` | Hit: `0.0%` | **Net PnL: `-100.08 EUR`**

### Independent Verification Payload
Compute `SHA256(canonical_json + '|' + salt)` to reproduce the pre-gate commitment hash:
```json
[{"delivery_date":"2027-01-02","execution":"BUY IDA1 / SELL IDA2","gate":"G2_POST_DA","pair":"IDA1-IDA2","period_cet":"H18Q3","side":"BUY","slot":1,"sp":71,"volume_mwh":21.43},{"delivery_date":"2027-01-02","execution":"BUY IDA1 / SELL IDA2","gate":"G2_POST_DA","pair":"IDA1-IDA2","period_cet":"H17Q4","side":"BUY","slot":2,"sp":68,"volume_mwh":21.43}]
```
