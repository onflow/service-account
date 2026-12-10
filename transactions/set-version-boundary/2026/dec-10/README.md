# Set version boundary

> **Date**: December 10th, 2026 — Mainnet HCU 16 to `v0.52.0-rc.1`

## Context

Sets the block height at which Flow nodes stop and restart on a new version. For the December 10th HCU, the target version is `v0.52.0-rc.1`.

The stop height is `current finalized height + 2000` and must be filled into [`arguments.json`](./arguments.json) immediately before the build step. The buffer (~33 min at 1s block time) covers multi-sign co-ordination.

## Transaction

- Script: [`../../../../templates/set_version_boundary.cdc`](../../../../templates/set_version_boundary.cdc)
- Arguments: `major=0, minor=52, patch=0, preRelease="rc.1", blockHeight=<stop_height>` ([`arguments.json`](./arguments.json))

> **Signer workflow note**: every code block below is a complete copy-paste for one signer. The `git pull` at the top syncs the previous signer's RLP into your clone; the `git add` / `git commit` / `git push` at the bottom publishes your signed RLP for the next signer.

## Vishal Builds and Signs

```sh
# Signer 1 — vishal (AWS KMS, service idx 20) — builds + signs in one shot
git pull
flow transactions build ./templates/set_version_boundary.cdc \
  --network mainnet \
  --args-json "$(cat ./transactions/set-version-boundary/2026/dec-10/arguments.json)" \
  --proposer 0xe467b9dd11fa00df \
  --proposer-key-index 20 \
  --authorizer 0xe467b9dd11fa00df \
  --payer 0xe467b9dd11fa00df \
  --gas-limit 9999 \
  -x payload \
  --save ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-unsigned.rlp
flow transactions sign ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-unsigned.rlp \
  --signer vishal \
  --filter payload \
  --save ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-1.rlp
git add ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-unsigned.rlp ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-1.rlp
git commit -m "svb dec-10: unsigned rlp + vishal sign"
git push
```

## Layne Signs

```sh
# Signer 2 — layne (GCP KMS, service idx 19)
git pull
flow transactions sign ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-1.rlp \
  --signer layne \
  --filter payload \
  --save ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-2.rlp
git add ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-2.rlp
git commit -m "svb dec-10: layne sign"
git push
```

## Find Signs

```sh
# Signer 3 — find (GCP KMS, service idx 16)
git pull
flow transactions sign ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-2.rlp \
  --signer find \
  --filter payload \
  --save ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-3.rlp
git add ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-3.rlp
git commit -m "svb dec-10: find sign"
git push
```

## Kan Signs

```sh
# Signer 4 — kan (AWS KMS, service idx 22)
git pull
flow transactions sign ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-3.rlp \
  --signer kan \
  --filter payload \
  --save ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-4.rlp
git add ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-4.rlp
git commit -m "svb dec-10: kan sign"
git push
```

## Jordan Signs

```sh
# Signer 5 — jordan (AWS KMS, service idx 21; closes the envelope)
git pull
flow transactions sign ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-4.rlp \
  --signer jordan \
  --filter payload \
  --save ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-complete.rlp
git add ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-complete.rlp
git commit -m "svb dec-10: jordan sign"
git push
```

## Somebody Submits

```sh
git pull
flow transactions send-signed --network mainnet ./transactions/set-version-boundary/2026/dec-10/svb-dec-10-sig-complete.rlp
```

## Results

Sealed on Mainnet: TBD (filled in after submission)
