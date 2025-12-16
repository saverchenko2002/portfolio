### Part of:

On-chain trading platform ecosystem with multiple DeFi products (vesting, freezing, token vaults).

### Purpose:

This contract implements non-upgradeable multisignature wallet that was used as the owner on token contracts to strictly control token transfers and minting. It also served as the governance mechanism for executing contract upgrades, ensuring that critical actions require multiple approvals.

### MultiSign Transaction Lifecycle

1. Owner creates a new transaction using the `submitTransaction` function for further signers' validation.
2. Signer sign the created transaction using the function `confirmTransaction`.
3. After a minimum number of signatures, signers/owners can execute the transaction using the function `executeTransaction`.

### Features

- **Owners Management**: addOwner, replaceOwner.
- **Change Requirement**: Allows to change the number of required confirmations.
- **Transaction Management:** submitTransaction, confirmTransaction, revokeConfirmation, executeTransaction.
