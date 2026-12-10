# Re-enable permissionless contract deployment

> **Date**: December 10th, 2026 — reverse of [Nov 18, 2026 restriction](../../../restrict-contract-deployment/2026/nov-18/README.md) (PR #472)

## Context

Flips `/storage/isContractDeploymentRestricted` on the service account from `true` back to `false`, restoring permissionless contract deployment on Flow Mainnet. While set to `false`, any account can deploy new contracts without being listed in `/storage/authorizedAddressesToDeployContracts`.

**Scope — important**:

- ✅ Re-enables `signer.contracts.add(...)` from any account.
- ↔️ No change to `signer.contracts.update(...)` — updates were never blocked by the Nov 18 restriction.

This is the inverse of PR #472 and uses the same Cadence 1.0 transaction (`set_contract_deployment_restricted.cdc`) with `restricted: false`.

## Transaction

- Script: [`set_contract_deployment_restricted.cdc`](./set_contract_deployment_restricted.cdc)
- Argument: `restricted: Bool = false` ([`arguments.json`](./arguments.json))

> **Signer workflow note**: every code block below is a complete copy-paste for one signer. The `git pull` at the top syncs the previous signer's RLP into your clone; the `git add` / `git commit` / `git push` at the bottom publishes your signed RLP for the next signer. All work happens on branch `vishal/reenable-contract-deployment-2026-dec-10`.

## Vishal Builds

```sh
git pull
flow transactions build ./transactions/set-permissionless/2026/dec-10/set_contract_deployment_restricted.cdc \
  --network mainnet \
  --args-json "$(cat ./transactions/set-permissionless/2026/dec-10/arguments.json)" \
  --proposer 0xe467b9dd11fa00df \
  --proposer-key-index 20 \
  --authorizer 0xe467b9dd11fa00df \
  --payer 0xe467b9dd11fa00df \
  --gas-limit 9999 \
  -x payload \
  --save ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-unsigned.rlp
git add ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-unsigned.rlp
git commit -m "reenable: unsigned rlp"
git push
```

## Vishal Signs

```sh
# Signer 1 — vishal (AWS KMS, service idx 20)
git pull
export AWS_PROFILE=signer-1
flow transactions sign ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-unsigned.rlp \
  --signer vishal \
  --filter payload \
  --save ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-1.rlp
git add ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-1.rlp
git commit -m "reenable: vishal sign"
git push
```

## Layne Signs

```sh
# Signer 2 — layne (GCP KMS, service idx 19)
git pull
flow transactions sign ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-1.rlp \
  --signer layne \
  --filter payload \
  --save ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-2.rlp
git add ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-2.rlp
git commit -m "reenable: layne sign"
git push
```

## Find Signs

```sh
# Signer 3 — find (GCP KMS, service idx 16)
git pull
flow transactions sign ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-2.rlp \
  --signer find \
  --filter payload \
  --save ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-3.rlp
git add ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-3.rlp
git commit -m "reenable: find sign"
git push
```

## Kan Signs

```sh
# Signer 4 — kan (AWS KMS, service idx 22)
git pull
export AWS_PROFILE=signer-3
flow transactions sign ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-3.rlp \
  --signer kan \
  --filter payload \
  --save ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-4.rlp
git add ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-4.rlp
git commit -m "reenable: kan sign"
git push
```

## Jordan Signs

```sh
# Signer 5 — jordan (AWS KMS, service idx 21; closes the envelope)
git pull
export AWS_PROFILE=signer-2
flow transactions sign ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-4.rlp \
  --signer jordan \
  --filter payload \
  --save ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-complete.rlp
git add ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-complete.rlp
git commit -m "reenable: jordan sign"
git push
```

## Somebody Submits

```sh
git pull
flow transactions send-signed --network mainnet ./transactions/set-permissionless/2026/dec-10/reenable-dec-10-sig-complete.rlp
```

## Results

Sealed on Mainnet: [`10f9a4f203db58b5f2973a941b57410e1d8cd8e053b95b39886e89d5f95040de`](https://www.flowscan.io/tx/10f9a4f203db58b5f2973a941b57410e1d8cd8e053b95b39886e89d5f95040de)
