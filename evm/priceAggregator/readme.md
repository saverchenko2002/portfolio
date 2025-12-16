### Part of:

On-chain trading platform ecosystem with multiple DeFi products (vesting, freezing, token vaults).

### Purpose:

This contract implements an upgradeable prices aggregator used within an on-chain trading platform.  
It provides reliable and authenticated price data required for key trading actions (including position opening, adjustment, closure, liquidation processes, and PnL calculations).

### Description:

Price data originates from an off-chain **Pyth Oracle**, which provides external market data feeds. A backend bot controlled by addresses in the `_allowedSigners` list signs and submits this price data on-chain through this contract.

Since interactions with trades require price updates, users pay a fee on each transaction to compensate the oracle data providers. The `PriceAggregator` contract acts as the storage for these collected fees, which can later be claimed by the contract admin.

The signature verification implements a variation of **EIP-712** typed data signing, but in a simplified and less formalized manner.

### Features

#### User Features

- **Retrieve Latest Prices:** Users can query the most recent price information by ID.
- **Query Fees**: Users can calculate the total fees required for a set of price updates.

#### Integration Capabilities

- **Secure Price Updates:** Integrators can submit price updates signed by authorized signers, ensuring trustworthiness.
- **Admin Configurations:** Admins can manage authorized signers, update fees, and set parameters for price feed lifetimes.
- The interface of this contract is fully consistent with the interface of the Pyth contract.

#### Technical Details

- Uses OpenZeppelin's upgradeable contracts (`Ownable2StepUpgradeable`, `PausableUpgradeable`, `UUPSUpgradeable`).
- Uses OpenZeppelin's `EnumerableSet` to manage authorized signers, `ECDSA` and `MessageHashUtils` for signature verification.
- Includes replay protection by tracking used signatures.
