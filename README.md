# Community Rewards Distribution Smart Contract

A robust Clarity smart contract for managing community reward pools with proportional stake-based distributions on the Stacks blockchain.

## Overview

This contract enables communities to create reward pools where members stake tokens and earn proportional rewards. It features multi-admin support, platform fees, and secure fund management.

## Key Features

### 🏦 Pool Management
- **Create Pools**: Initialize reward pools with custom names and initial funding
- **Add Rewards**: Top up existing pools with additional rewards
- **Toggle Status**: Enable/disable pools for maintenance or emergencies
- **Multi-Admin**: Pool creators can assign multiple administrators

### 💰 Member Operations
- **Stake Tokens**: Join pools by staking any amount (tracked off-chain or symbolically)
- **Claim Rewards**: Receive proportional STX rewards based on stake percentage
- **Withdraw Stakes**: Remove stakes at any time
- **Emergency Withdraw**: Extract stakes when pools are deactivated

### 🔒 Security Features
- **Access Control**: Owner and admin-only functions with authorization checks
- **Platform Fee**: Configurable fee (default 2%) on deposits
- **Balance Validation**: Prevents over-withdrawal and insufficient balance issues
- **Comprehensive Error Handling**: 10 distinct error codes for debugging

## Smart Contract Functions

### Read-Only Functions

```clarity
(get-pool-info (pool-id uint))
```
Returns pool details including name, total rewards, stakes, status, and creator.

```clarity
(get-member-stake (pool-id uint) (member principal))
```
Returns member's stake amount, claim history, and join date.

```clarity
(calculate-pending-rewards (pool-id uint) (member principal))
```
Calculates claimable rewards based on current stake percentage.

```clarity
(is-pool-admin (pool-id uint) (admin principal))
```
Checks if an address has admin privileges for a pool.

### Public Functions

#### Pool Management

```clarity
(create-pool (name (string-ascii 50)) (initial-rewards uint))
```
Creates a new reward pool. Platform fee is deducted from initial rewards.
- **Returns**: New pool ID
- **Transfers**: STX from sender to contract

```clarity
(add-rewards-to-pool (pool-id uint) (amount uint))
```
Adds more rewards to an existing active pool.
- **Requires**: Pool must be active
- **Transfers**: STX from sender to contract

```clarity
(toggle-pool-status (pool-id uint))
```
Activates or deactivates a pool.
- **Authorization**: Contract owner or pool admin

```clarity
(add-pool-admin (pool-id uint) (new-admin principal))
```
Grants admin privileges to another address.
- **Authorization**: Contract owner or pool creator

#### Member Operations

```clarity
(stake-in-pool (pool-id uint) (amount uint))
```
Increases member's stake in a pool. First-time stakers are automatically registered.
- **Requires**: Pool must be active

```clarity
(claim-rewards (pool-id uint))
```
Claims pending rewards proportional to stake.
- **Calculation**: `(member_stake / total_stakes) × total_rewards`
- **Transfers**: STX from contract to member

```clarity
(withdraw-stake (pool-id uint) (amount uint))
```
Reduces stake amount. Does not affect already earned rewards.

```clarity
(emergency-withdraw (pool-id uint))
```
Withdraws entire stake when pool is inactive.
- **Requires**: Pool must be deactivated

#### Administrative

```clarity
(update-platform-fee (new-fee uint))
```
Updates platform fee percentage (max 10%).
- **Authorization**: Contract owner only

```clarity
(distribute-rewards-bulk (pool-id uint) (members (list 50 principal)))
```
Processes rewards for multiple members (admin utility).
- **Authorization**: Contract owner or pool admin
- **Limit**: 50 members per call

## Reward Calculation

Rewards are distributed proportionally based on stake percentages:

```
Member Share (basis points) = (member_stake / total_stakes) × 10000
Pending Rewards = (total_pool_rewards × member_share) / 10000
```

**Example:**
- Pool has 1000 STX rewards
- Total stakes: 10,000 units
- Member A stakes: 2,500 units
- Member A's share: 25% → Can claim 250 STX

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| u100 | `err-owner-only` | Operation requires contract owner |
| u101 | `err-not-found` | Pool or stake not found |
| u102 | `err-already-exists` | Resource already exists |
| u103 | `err-insufficient-balance` | Insufficient funds for operation |
| u104 | `err-zero-amount` | Amount must be greater than zero |
| u105 | `err-invalid-percentage` | Fee percentage exceeds maximum |
| u106 | `err-pool-inactive` | Pool is not active |
| u107 | `err-unauthorized` | Caller lacks required permissions |
| u108 | `err-no-stake` | Member has no stake in pool |
| u109 | `err-distribution-failed` | Bulk distribution failed |

## Usage Example

### Creating and Managing a Pool

```clarity
;; 1. Create a pool with 10,000 STX
(contract-call? .community-rewards create-pool "Dev Team Rewards" u10000000000)
;; Returns: (ok u1) - Pool ID 1 created

;; 2. Members stake (off-chain tracking)
(contract-call? .community-rewards stake-in-pool u1 u2500)

;; 3. Add more rewards
(contract-call? .community-rewards add-rewards-to-pool u1 u5000000000)

;; 4. Member claims rewards
(contract-call? .community-rewards claim-rewards u1)
;; Returns: (ok u2500000000) - Claimed 2,500 STX

;; 5. Deactivate pool for maintenance
(contract-call? .community-rewards toggle-pool-status u1)
```

## Security Considerations

1. **Platform Fees**: 2% fee applied to all deposits (configurable up to 10%)
2. **Access Control**: Critical functions restricted to owner/admins
3. **Reentrancy Protection**: Uses Clarity's built-in safety features
4. **Balance Checks**: All transfers validated before execution
5. **Emergency Mode**: Inactive pools allow stake withdrawal only

## Gas Optimization

- Uses efficient map lookups
- Minimizes storage operations
- Batch processing for multiple members (up to 50)
- Read-only functions for off-chain calculations

## Deployment

1. Deploy contract to Stacks blockchain
2. Contract deployer becomes owner
3. Create pools using `create-pool`
4. Share pool IDs with community members
5. Members stake and claim rewards
