### Part of:

On-chain trading platform ecosystem with multiple DeFi products (vesting, freezing, token vaults).

### Purpose:

This contract implements an upgradeable token lock-up vault that offers enhanced rewards for locking tokens over an extended period. It allows users to participate in pools by depositing their tokens and claiming accumulated rewards proportional to their share in the corresponding pool.

### Description:

The contract is designed to allow the creation of multiple independent pools, each supporting different deposit and reward tokens.

Each lock-up period corresponds to its own multiplier that adjusts the rewards. The rewards are calculated based on the number of blocks elapsed, with a defined base reward amount per fixed number of blocks.

Originally, the entire ecosystem was deployed on `DeFiChain`, which required implementing a migration function. The migration data is assembled off-chain to enable transferring user deposits, since cross-chain protocols did not support `DeFiChain` at that point.

Participation in pools and all related operations (`deposit`, `withdrawal`, and `claiming rewards`) include fees designed to reduce token emission.

Additionally, the contract supports launching token distribution events (`airdrops`) for pool participants.

There is also was a possibility to obtain NFTs, which grant an additional multiplier bonus to the rewards earned by holders.

### Features

#### User Features

- **Deposit:** Allows a user to deposit tokens into a specific pool. locked for a given period.
- **Withdraw**: Allows users to withdraw tokens from their deposit (after fullfilling lock period requirements).
- **Claim**: Allows a user to claim his rewards.

#### Admin Features

- **Add Pool**: Adds a new pool by specifying the base and reward tokens, the reward configuraration and associated fees.
- **Set Pool Info**: Updates pool reward configuration.
- **Set Pool Fee**: Allows changing the fee configuration for a specific pool.
- **Set Rewards Congifuration**: Function to configure reward rates.
- **Add rewards**: Used by another SC to add rewards to the system.
- **Make Migration**: Migrates user deposit from migration SC to this contract.

#### Preview Features

- **Pending Reward**: Allows to preview the pending reward for a specific deposit.
- **APR**: Returns the APR for a given pool and lock period.

#### Technical Details

- Uses OpenZeppelin’s upgradeable contracts (`OwnableUpgradeable`, `PausableUpgradeable`, `UUPSUpgradeable`) for access control, emergency stops, and upgradeability.
- Uses `SafeERC20` for secure token transfers.
