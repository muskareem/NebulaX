# NebulaX - Interstellar Mining and Resource Extraction Protocol

A decentralized space mining protocol for extracting cosmic resources on the Stacks blockchain. SpaceForge enables players to discover asteroid belts, deploy mining rigs, and extract valuable resources in a gamified DeFi environment.

## Overview

NebulaX simulates an interstellar mining operation where participants can:
- Discover new asteroid belts with unique mineral compositions
- Deploy mining rigs using STX as fuel
- Extract resources over time based on investment and asteroid yield
- Manage a space station with operational controls

## Key Features

### 🚀 **Asteroid Discovery**
- Station commanders can discover new asteroid belts
- Each asteroid has unique properties: mineral type, extraction yield, fuel requirements, and orbit duration
- Configurable mining parameters for balanced gameplay

### ⛏️ **Mining Operations**
- Deploy mining rigs to asteroids using STX as fuel
- Automatic resource accumulation over time based on fuel investment
- Orbital mechanics affect extraction timing and yield

### 💰 **Resource Management**
- Extract accumulated resources as STX rewards
- Station vault manages all invested fuel
- Resource stockpile system for sustainable rewards

### 🎮 **Gamification Elements**
- Station operational status controls
- Emergency evacuation procedures
- Commander privileges and station management

## Contract Architecture

### Data Structures

#### Asteroid Belts
```clarity
{
  mineral-type: (string-ascii 32),     // Type of mineral (e.g., "Dilithium", "Unobtainium")
  extraction-yield: uint,              // Base yield rate for calculations
  min-fuel-cost: uint,                 // Minimum STX required to deploy rig
  orbit-duration: uint,                // Blocks until rig can be recalled
  total-extracted: uint,               // Total fuel invested in this asteroid
  minable: bool                        // Whether asteroid is currently active
}
```

#### Mining Rigs
```clarity
{
  fuel-invested: uint,                 // STX amount invested as fuel
  deployment-time: uint,               // Block height when rig was deployed
  last-extraction: uint,               // Last block when resources were extracted
  resources-mined: uint                // Accumulated resources ready for extraction
}
```

### Key Functions

#### For Station Commander

**`discover-asteroid`**
```clarity
(discover-asteroid mineral-type extraction-yield min-fuel-cost orbit-duration)
```
Creates a new asteroid belt with specified parameters.

**`update-asteroid`**
```clarity
(update-asteroid asteroid-id extraction-yield minable)
```
Modifies existing asteroid parameters.

**`replenish-stockpile`**
```clarity
(replenish-stockpile amount)
```
Adds STX to the resource stockpile for miner rewards.

**`toggle-station-status`**
```clarity
(toggle-station-status)
```
Controls station operational status.

#### For Miners

**`deploy-rig`**
```clarity
(deploy-rig asteroid-id fuel)
```
Deploys a mining rig to an asteroid with specified fuel investment.

**`extract-resources`**
```clarity
(extract-resources asteroid-id)
```
Claims accumulated mining rewards.

**`recall-rig`**
```clarity
(recall-rig asteroid-id)
```
Recalls rig after orbit duration completes, returning fuel investment.

## Resource Calculation

Resources are calculated using the formula:
```
extractable_resources = (fuel_invested × extraction_yield × blocks_elapsed) ÷ 52560
```

This creates an annual extraction rate where:
- Higher fuel investment = more resources
- Higher asteroid yield = more efficient extraction
- Time accumulates resources linearly

## Getting Started

### Prerequisites
- Stacks wallet with STX balance
- Access to Stacks blockchain (mainnet or testnet)

### Deployment
1. Deploy the contract to Stacks blockchain
2. The deployer becomes the initial station commander
3. Commander must replenish the resource stockpile before mining can begin
4. Set station status to operational

### For Station Commanders
1. **Initialize Station**
   ```clarity
   (replenish-stockpile u1000000) ;; Add 1 STX to stockpile
   (toggle-station-status)        ;; Set station operational
   ```

2. **Create Asteroid Belts**
   ```clarity
   (discover-asteroid "Dilithium" u100 u10000 u1000)
   ```

### For Miners
1. **Deploy Mining Rig**
   ```clarity
   (deploy-rig u1 u50000) ;; Deploy to asteroid 1 with 0.05 STX fuel
   ```

2. **Monitor Progress**
   ```clarity
   (calculate-extractable-resources miner-address u1)
   ```

3. **Extract Resources**
   ```clarity
   (extract-resources u1)
   ```

4. **Recall Rig** (after orbit duration)
   ```clarity
   (recall-rig u1)
   ```

## Read-Only Functions

- `get-station-commander` - Returns current station commander
- `is-station-offline` - Checks station operational status
- `get-asteroid-info` - Returns asteroid properties
- `get-mining-rig` - Returns rig information for specific miner/asteroid
- `calculate-extractable-resources` - Calculates current extractable resources
- `get-total-asteroids` - Returns total number of discovered asteroids
- `get-station-vault` - Returns total STX in station vault
- `get-resource-stockpile` - Returns available reward pool

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 300 | `err-commander-only` | Function restricted to station commander |
| 301 | `err-not-authorized` | Caller not authorized for action |
| 302 | `err-insufficient-fuel` | Insufficient STX balance |
| 303 | `err-invalid-fuel` | Invalid fuel amount (must be > 0) |
| 304 | `err-asteroid-not-found` | Asteroid ID does not exist |
| 305 | `err-already-mining` | Miner already has rig on this asteroid |
| 306 | `err-not-mining` | No mining rig found for miner/asteroid |
| 307 | `err-invalid-asteroid` | Asteroid not minable |
| 308 | `err-station-offline` | Station is not operational |
| 309 | `err-invalid-orbit` | Invalid orbital parameters |
| 310 | `err-extraction-incomplete` | Orbit duration not yet complete |

## Security Features

### Access Control
- Station commander privileges for critical functions
- Mining rig ownership verification
- Fuel investment validation

### Economic Security
- Minimum fuel requirements prevent spam
- Orbit duration prevents immediate extraction
- Resource stockpile limits prevent over-extraction

### Emergency Procedures
- Station can be taken offline
- Emergency evacuation function for fund recovery
- Commander transfer capability

## Game Economics

### For Miners
- **Investment**: Pay STX as fuel to deploy rigs
- **Returns**: Extract accumulated resources as STX rewards
- **Risk**: Fuel is locked during orbit duration
- **Strategy**: Choose asteroids based on yield vs. cost efficiency

### For Station Commanders
- **Responsibilities**: Maintain resource stockpile, discover new asteroids
- **Revenue**: Keep portion of station vault for operations
- **Control**: Manage asteroid parameters and station status

## Development

### Testing
Test the contract using Clarinet or Stacks testnet:

```bash
clarinet test
clarinet console
```

### Integration
The contract can be integrated with:
- Web frontends for user interfaces
- Gaming platforms for enhanced UX
- DeFi protocols for advanced tokenomics

## Roadmap

- [ ] NFT integration for unique mining rigs
- [ ] Multi-token support for different resource types
- [ ] Staking mechanisms for enhanced yields
- [ ] Governance tokens for protocol decisions
- [ ] Cross-chain bridge for resource trading

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test thoroughly on testnet
4. Submit pull request with documentation