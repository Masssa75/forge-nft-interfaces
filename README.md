# FORGE NFT Interface Hub

Professional Web3 interfaces for FORGE NFT management and portfolio viewing on PulseChain.

## 🚀 Live Demo

- **Main Hub**: [https://your-forge-site.netlify.app](https://your-forge-site.netlify.app)
- **Admin Interface**: [https://your-forge-site.netlify.app/admin](https://your-forge-site.netlify.app/admin)
- **Portfolio Viewer**: [https://your-forge-site.netlify.app/portfolio](https://your-forge-site.netlify.app/portfolio)

## 🔥 Features

### Admin Interface (`/admin`)
- **🎁 Bulk Minting**: Mint 1-50 NFTs per transaction
- **👑 Ownership Management**: Transfer contract ownership safely
- **🎯 Contract Switching**: Toggle between production FORGE and test contracts
- **📊 Real-time Stats**: Live contract statistics and gas prices
- **🔍 Owner Verification**: Check current contract owner
- **⚠️ Safety Features**: Multi-step confirmations with contract details

### Portfolio Viewer (`/portfolio`)
- **🖼️ Real IPFS Images**: Loads actual NFT artwork from IPFS
- **⚡ Progressive Loading**: Shows NFTs immediately, loads images in batches
- **📱 Responsive Design**: Beautiful on desktop and mobile
- **📊 Portfolio Stats**: Total NFTs, collections, PLS balance
- **🎨 Smart Fallbacks**: Gradient placeholders for failed image loads
- **📄 Pagination**: 20 NFTs per page for optimal performance

## 🌐 Network Support

- **Primary**: PulseChain (Chain ID: 369)
- **Contract**: `0x8F520Ea91432eFEABcd99E5d3FeD1759E5812A74`
- **Explorer**: [PulseScan](https://otter.pulsechain.com/address/0x8F520Ea91432eFEABcd99E5d3FeD1759E5812A74)

## 🛠️ Technical Stack

- **Frontend**: Pure HTML/CSS/JavaScript (no frameworks)
- **Web3**: ethers.js v5.7.2
- **Deployment**: Netlify
- **Network**: PulseChain RPC
- **Storage**: IPFS for NFT metadata

## 📁 Project Structure

```
Forge/
├── public/
│   ├── index.html          # Main landing page
│   ├── admin.html          # Admin interface
│   └── portfolio.html      # Portfolio viewer
├── package.json            # Project configuration
├── netlify.toml           # Netlify deployment config
└── README.md              # This file
```

## 🚀 Deployment

### One-Click Netlify Deploy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/your-username/forge-nft-interfaces)

### Manual Deployment

1. **Connect Repository**: Link your GitHub repo to Netlify
2. **Build Settings**:
   - Build command: `npm run build`
   - Publish directory: `public`
3. **Deploy**: Automatic deployment on every push

## 🔧 Development

```bash
# Clone the repository
git clone https://github.com/your-username/forge-nft-interfaces.git

# Navigate to project
cd forge-nft-interfaces

# Serve locally (any HTTP server)
python -m http.server 8000
# or
npx serve public
```

## 🔐 Security Features

- **Multi-step Confirmations**: Prevents accidental ownership transfers
- **Contract Verification**: Shows contract details in all warnings
- **Safe Testing**: Test contract support for practice
- **Read-only Portfolio**: Portfolio viewer requires no special permissions
- **Network Validation**: Automatic PulseChain network switching

## 📝 Usage

### For Contract Owners:
1. Visit `/admin` for contract management
2. Connect MetaMask to PulseChain
3. Use bulk minting for efficient NFT creation
4. Transfer ownership safely when needed

### For NFT Holders:
1. Visit `/portfolio` to view your collection
2. Enter your wallet address or connect MetaMask
3. Browse your NFT gallery with real images
4. Share your portfolio URL with others

## 🛡️ Safety Notes

- Always verify contract addresses before transactions
- Test ownership transfers on test contracts first
- Keep your wallet secure and never share private keys
- Double-check network (PulseChain) before signing transactions

## 📞 Support

For technical support or feature requests, please open an issue in the repository.

---

**Built for the FORGE NFT community on PulseChain** 🔥