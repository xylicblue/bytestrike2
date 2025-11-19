# Getting Started with ByteStrike

Complete guide to start trading perpetual futures on ByteStrike (Sepolia Testnet).

**Time required**: ~10 minutes
**Cost**: Free (testnet tokens)
**Prerequisite**: $5+ worth of ETH on Ethereum Mainnet

---

## Prerequisites

### 1. Wallet Setup

**Install MetaMask** (or any Web3 wallet):
- Download: https://metamask.io
- Create a new wallet or import existing
- **Securely backup your seed phrase**

### 2. Mainnet ETH Requirement (Important)

Most Sepolia faucets require proof of mainnet activity to prevent spam.

**You need**: ~$5 worth of ETH on Ethereum Mainnet

**Why?**
- Faucets verify you're a real user, not a bot
- Some check for 0.001 ETH balance on mainnet
- Others require GitHub account with activity or Alchemy account with usage

**Options if you don't have mainnet ETH**:
1. Purchase small amount (~$5-10) from exchange (Coinbase, Binance)
2. Receive from a friend
3. Use faucets that don't require mainnet balance (limited options)

---

## Step 1: Get Sepolia ETH (Gas Fees)

You need Sepolia ETH to pay for transaction gas fees.

### Recommended Faucets (Choose One)

**Alchemy Faucet** (Recommended - requires Alchemy account):
1. Go to: https://sepoliafaucet.com
2. Sign in with Alchemy (free account)
3. Paste your wallet address
4. Click "Send Me ETH"
5. Receive: 0.5 ETH (usually within 30 seconds)

**Infura Faucet** (requires account):
1. Go to: https://www.infura.io/faucet/sepolia
2. Sign in with Infura account
3. Request ETH
4. Receive: 0.5 ETH

**QuickNode Faucet**:
1. Go to: https://faucet.quicknode.com/ethereum/sepolia
2. Connect wallet
3. Request ETH
4. Receive: 0.1 ETH

**Google Cloud Faucet** (requires Google account):
1. Go to: https://cloud.google.com/application/web3/faucet/ethereum/sepolia
2. Sign in with Google
3. Paste address
4. Receive: 0.05 ETH

**Recommended amount**: 0.1-0.5 ETH (enough for ~50-500 transactions)

---

## Step 2: Connect to ByteStrike

### Access the Platform

**Local Development**:
```bash
cd /path/to/byte-strike/bstemp
npm install
npm run dev
```
Open: http://localhost:5173

**Production** (when deployed):
Visit: [your-production-url]

### Connect Your Wallet

1. Click **"Connect Wallet"** button (top-right)
2. Select **MetaMask** from the modal
3. Click **"Connect"** in MetaMask popup
4. Approve the connection request

**Verification**: You should see your wallet address displayed and a green status indicator.

### Switch to Sepolia Network

If you see a "Wrong Network" warning:

1. Click **"Switch to Sepolia"** button
2. Approve the network switch in MetaMask
3. Page will reload on correct network

**Manual Setup** (if needed):
1. Open MetaMask → Settings → Networks → Add Network
2. Network Name: `Sepolia`
3. RPC URL: `https://sepolia.infura.io/v3/YOUR_KEY`
4. Chain ID: `11155111`
5. Symbol: `ETH`
6. Explorer: `https://sepolia.etherscan.io`

---

## Step 3: Get Test USDC (Trading Capital)

ByteStrike uses mock USDC for trading on testnet.

### Mint USDC via Frontend

1. Find **"Mint 10,000 USDC"** button in the trading panel
2. Click the button
3. Confirm transaction in MetaMask
4. Wait ~15 seconds for confirmation
5. **You now have 10,000 test USDC**

### Mint USDC via CLI (Alternative)

```bash
# Mint 10,000 USDC (amount is in 6 decimal format: 10000 * 1e6 = 10000000000)
cast send 0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7 \
  "mint(address,uint256)" \
  YOUR_WALLET_ADDRESS \
  10000000000 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

**Check your balance**:
```bash
cast call 0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7 \
  "balanceOf(address)" \
  YOUR_WALLET_ADDRESS \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
```

---

## Step 4: Deposit Collateral

Before trading, you must deposit USDC as collateral.

### Approve USDC Spending (First Time Only)

**Via Frontend**: The app will prompt you automatically on first deposit.

**Via CLI**:
```bash
# Approve ClearingHouse to spend your USDC
cast send 0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7 \
  "approve(address,uint256)" \
  0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  115792089237316195423570985008687907853269984665640564039457584007913129639935 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

This approves maximum amount so you only need to do it once.

### Deposit USDC

**Recommended first deposit**: 1,000-5,000 USDC

**Via Frontend**:
1. Navigate to collateral/deposit section
2. Enter amount (e.g., 5000)
3. Click "Deposit"
4. Confirm transaction in MetaMask
5. Wait for confirmation

**Via CLI**:
```bash
# Deposit 5,000 USDC (5000 * 1e6 = 5000000000)
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "deposit(address,uint256)" \
  0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7 \
  5000000000 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

**Verification**: Check your deposited collateral balance:
```bash
cast call 0x7109D4E5368476a2FeCaACCfDbd9E77284C5987C \
  "balanceOf(address,address)" \
  YOUR_WALLET_ADDRESS \
  0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
```

---

## Step 5: Open Your First Position

Now you're ready to trade!

### Understanding the Market

**Active Market**: ETH-PERP-V2
- Market ID: `0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28`
- Current Mark Price: ~$3.75 (testnet price)
- Oracle Price: $3.75

### Open a Long Position (Betting Price Goes Up)

**Via Frontend**:
1. Select **ETH-PERP-V2** market
2. Click **"Buy"** tab
3. Enter size: `0.1` ETH (start small)
4. Set price limit (or leave at default for market order)
5. Click **"Buy Long"**
6. Confirm transaction
7. Wait for confirmation

**Via CLI**:
```bash
# Open 0.1 ETH LONG position
# Parameters: marketId, isLong (true), size (0.1 ETH in wei), priceLimit (0 = no limit)
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "openPosition(bytes32,bool,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  true \
  100000000000000000 \
  0 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

### Open a Short Position (Betting Price Goes Down)

**Via CLI**:
```bash
# Open 0.1 ETH SHORT position
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "openPosition(bytes32,bool,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  false \
  100000000000000000 \
  0 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

### Using Price Limits (Slippage Protection)

Price limits protect you from unexpected slippage:

**For Longs** (buying): Set maximum price you'll pay
```bash
# Long with max price of $4.00 (4e18)
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "openPosition(bytes32,bool,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  true \
  100000000000000000 \
  4000000000000000000 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

**For Shorts** (selling): Set minimum price you'll accept
```bash
# Short with min price of $3.50 (3.5e18)
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "openPosition(bytes32,bool,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  false \
  100000000000000000 \
  3500000000000000000 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

---

## Step 6: Monitor Your Position

### Check Position Status

**Via CLI**:
```bash
cast call 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "getPosition(address,bytes32)" \
  YOUR_WALLET_ADDRESS \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
```

**Returns** (PositionView struct):
- `size`: Position size in wei (positive = long, negative = short)
- `margin`: Collateral locked for this position
- `entryPriceX18`: Average entry price (18 decimals)
- `lastFundingIndex`: Last settled funding rate
- `realizedPnL`: Realized profit/loss

### Check Current Prices

**Mark Price** (trading price from vAMM):
```bash
cast call 0x3f9b634b9f09e7F8e84348122c86d3C2324841b5 \
  "getMarkPrice()" \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
# Returns price in 18 decimals (e.g., 3750000000000000000 = $3.75)
```

**Index Price** (oracle reference price):
```bash
cast call 0x3cA2Da03e4b6dB8fe5a24c22Cf5EB2A34B59cbad \
  "getPrice(string)" \
  "ETH" \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
```

### Calculate Your PnL

**Unrealized PnL Formula**:
```
For Longs:  PnL = (currentPrice - entryPrice) * positionSize
For Shorts: PnL = (entryPrice - currentPrice) * positionSize
```

**Example**:
- Entry: 0.1 ETH Long @ $3.75
- Current: $3.80
- PnL = ($3.80 - $3.75) * 0.1 = $0.005 profit

---

## Step 7: Close Your Position

### Close Entire Position

**Via CLI**:
```bash
# Close entire 0.1 ETH position
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "closePosition(bytes32,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  100000000000000000 \
  0 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

### Close Partial Position

```bash
# Close only 0.05 ETH of your 0.1 ETH position
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "closePosition(bytes32,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  50000000000000000 \
  0 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

### Close with Price Limit

**For closing Long** (you're selling, so set minimum price):
```bash
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "closePosition(bytes32,uint128,uint256)" \
  0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28 \
  100000000000000000 \
  3700000000000000000 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

---

## Step 8: Withdraw Funds

After closing positions, withdraw your collateral.

### Withdraw USDC

**Via CLI**:
```bash
# Withdraw 5,000 USDC back to wallet
cast send 0x445Fa8890562Ec6220A60b3911C692DffaD49AcB \
  "withdraw(address,uint256)" \
  0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7 \
  5000000000 \
  --rpc-url https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY \
  --private-key YOUR_PRIVATE_KEY
```

**Note**: You can only withdraw collateral that isn't reserved for open positions.

---

## Important Concepts

### Margin Requirements

**Initial Margin Requirement (IMR)**:
- Minimum collateral required to open a position
- Default: 10% of notional value
- Example: To open $37.50 position (10 ETH @ $3.75), need ~$3.75 margin

**Maintenance Margin Requirement (MMR)**:
- Minimum collateral to keep position open
- Default: 6.25% of notional value
- Below this = liquidation risk

### Funding Rates

Funding rates balance long/short positions:
- **Positive rate**: Longs pay shorts (when mark > index)
- **Negative rate**: Shorts pay longs (when mark < index)
- Settled automatically on each trade
- Payments deducted/added to your margin

### Liquidation

If your margin falls below MMR:
- Your position can be forcefully closed
- Liquidation penalty applied (5%)
- Remaining collateral returned to you
- Whitelisted liquidators execute liquidations

---

## Contract Addresses (Sepolia)

**Core Contracts**:
- ClearingHouse: `0x445Fa8890562Ec6220A60b3911C692DffaD49AcB`
- CollateralVault: `0x7109D4E5368476a2FeCaACCfDbd9E77284C5987C`
- MarketRegistry: `0x937F40013B088832919992E0Bd0D0F48520dC964`

**Market Infrastructure**:
- vAMM (ETH-PERP-V2): `0x3f9b634b9f09e7F8e84348122c86d3C2324841b5`
- Oracle: `0x3cA2Da03e4b6dB8fe5a24c22Cf5EB2A34B59cbad`
- InsuranceFund: `0x3C1085dF918a38A95F84945E6705CC857b664074`
- FeeRouter: `0xa75839A6D2Bb2f47FE98dc81EC47eaD01D4A2c1F`

**Test Tokens**:
- Mock USDC: `0x8C68933688f94BF115ad2F9C8c8e251AE5d4ade7`
- Mock WETH: `0xc696f32d4F8219CbA41bcD5C949b2551df13A7d6`

**Market IDs**:
- ETH-PERP-V2: `0x385badc5603eb47056a6bdcd6ac81a50df49d7a4e8a7451405e580bd12087a28`
- ETH-PERP (deprecated): `0x352291f10e3a0d4a9f7beb3b623eac0b06f735c95170f956bc68b2f8b504a35d`

---

## Troubleshooting

### "Insufficient funds for gas"
- **Cause**: No Sepolia ETH in wallet
- **Fix**: Get ETH from faucet (Step 1)

### "Wrong network" warning
- **Cause**: Wallet not on Sepolia
- **Fix**: Switch network in MetaMask or click "Switch to Sepolia"

### "Transaction failed"
- **Causes**:
  - Not enough gas
  - Insufficient collateral
  - Position would breach margin requirements
  - Price limit exceeded (slippage protection triggered)
- **Fix**: Check balances and increase limits

### "Approve failed" or "Allowance insufficient"
- **Cause**: Haven't approved USDC spending
- **Fix**: Run approval transaction first (Step 4)

### Faucet requires mainnet balance
- **Cause**: Anti-spam protection
- **Fix**: Need $5+ ETH on mainnet (see Prerequisites)
- **Alternative**: Try different faucet or ask in Discord for testnet ETH

### Position not showing
- **Cause**: Transaction still pending or failed
- **Fix**:
  - Check transaction on Etherscan
  - Wait for confirmation (~15 seconds)
  - Verify you used correct market ID

---

## Quick Reference

### Size Conversions (Wei)
- 0.01 ETH = 10000000000000000
- 0.1 ETH = 100000000000000000
- 1 ETH = 1000000000000000000

### USDC Amounts (6 decimals)
- 100 USDC = 100000000
- 1,000 USDC = 1000000000
- 10,000 USDC = 10000000000

### Price Format (18 decimals)
- $1.00 = 1000000000000000000
- $3.75 = 3750000000000000000
- $10.00 = 10000000000000000000

---

## Safety Reminders

1. **This is Sepolia Testnet** - No real money at risk
2. **Never share private keys** - Only you should have access
3. **Start small** - Begin with 0.1 ETH positions to learn
4. **Monitor margin** - Don't use 100% of your collateral
5. **Understand liquidation** - Know your liquidation price
6. **Check gas** - Keep enough ETH for transaction fees

---

## Summary: Complete Trading Flow

1. **Setup wallet** and get $5+ mainnet ETH (one-time)
2. **Get Sepolia ETH** from faucet for gas
3. **Connect wallet** to ByteStrike
4. **Mint test USDC** (10,000 tokens)
5. **Approve and deposit** collateral (1,000-5,000 USDC)
6. **Open position** (start with 0.1 ETH)
7. **Monitor** prices and PnL
8. **Close position** when ready
9. **Withdraw** collateral if desired

**Congratulations! You're now ready to trade perpetual futures on ByteStrike.**

---

## Additional Resources

- **Trading Commands**: See `TRADING_GUIDE.md` for comprehensive CLI commands
- **Architecture**: See `CLAUDE.md` for full protocol documentation
- **Quick Reference**: See `USER_QUICK_START.md` for condensed guide
- **Sepolia Explorer**: https://sepolia.etherscan.io

**Questions or issues?** Check the troubleshooting section above or reach out on our community channels.
