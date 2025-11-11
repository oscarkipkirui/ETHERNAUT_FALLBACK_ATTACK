# Ethernaut Fallback — Reproducible Exploit

**Author:** oscar kipkirui  
**Target contract:** Fallback level — Ethernaut instance (address: `0x...`)  
**Date:** 2025-11-11

## Summary

Short explanation: I exploited the Fallback contract by:

1. calling `contribute()` with 1 wei from attacker account,
2. sending a raw 1 wei transaction (no data) to trigger `receive()`/`fallback()` which sets `owner = msg.sender`,
3. calling `withdraw()` as owner to drain funds.

## Files

- `scripts/reproduce.sh` — script that reproduces the exploit (uses `cast`; reads `.env`)
- `.env.example` — example env variables (do NOT commit real private keys)
- `outputs/tx-hashes.txt` — recorded transactions (populated when you run the script)
- `notes.md` — step-by-step notes and observations

## How to reproduce (safe)

1. Clone repo.
2. Copy `.env.example` → `.env` and fill `RPC_URL`, `PRIVATE_KEY` (test/burner account only), `TARGET_ADDRESS`.
3. Ensure `cast` is installed and available.
4. `chmod +x scripts/reproduce.sh`
5. `mkdir -p outputs/screenshots` (optional)
6. `./scripts/reproduce.sh`

**Important:** do not use a mainnet account with real funds. Use a burner testnet account.

## Recorded outputs

After running the script, check `outputs/tx-hashes.txt` and any screenshots in `outputs/screenshots/` for the confirmations and Etherscan links.

## Notes, lessons learned

(Write your write-up here: what you observed, tricky parts, how you confirmed success.)

## License

MIT
