# Etherparty - Frontier Era Bytecode Verification

Bytecode verification for three identical `Etherparty` string-storage contracts deployed on August 8, 2015 (Frontier Day 1).

Part of [Ethereum History](https://ethereumhistory.com) and [Awesome Ethereum Proofs](https://github.com/cartoonitunes/awesome-ethereum-proofs).

## Contracts

| Address | Block | Transaction |
|---|---|---|
| [0x8200b7230d552862942875355f71fe4617e814d6](https://etherscan.io/address/0x8200b7230d552862942875355f71fe4617e814d6) | 55,345 | [0xf968cd78...](https://etherscan.io/tx/0xf968cd78c874a57335293afd3d3987aa3260063a3b80c85b62b3074abd89af55) |
| [0x139f75ea7dd0ef5e115ae53e863ccc96dbd9a2f6](https://etherscan.io/address/0x139f75ea7dd0ef5e115ae53e863ccc96dbd9a2f6) | 55,345 | [0x85212093...](https://etherscan.io/tx/0x852120931ae5fd6058b802411be4b9c60c6ec815dc55a7b821454a107bcd22d3) |
| [0xced179cb113196835dd7f06a036ed2828361154c](https://etherscan.io/address/0xced179cb113196835dd7f06a036ed2828361154c) | 55,355 | [0x9888f1b0...](https://etherscan.io/tx/0x9888f1b0d684daa0c5710bf4e8954e549c39708e7520694e4d038a479ed50bf0) |

## Verified Source

```solidity
contract Etherparty {
    string name = "Etherparty";
    function get() constant returns (string) { return name; }
}
```

## Compiler

- **Compiler:** soljson v0.1.1+commit.6ff4cd6a
- **Optimizer:** OFF
- **Bytecode size:** 499 bytes (creation bytecode)
- **Match:** Exact byte-for-byte match for all 3 contracts

All three contracts are byte-for-byte identical. The creation bytecode is stored directly in EthereumHistory (no separate runtime extraction needed).

## Verification

```bash
# Download the compiler
curl -O https://ethereum.github.io/solc-bin/bin/soljson-v0.1.1+commit.6ff4cd6a.js
node -e "
var solc = require('./soljson-v0.1.1+commit.6ff4cd6a.js');
var output = solc.cwrap('compileString', 'string', ['string', 'number'])('$(cat Etherparty.sol)', 0);
var result = JSON.parse(output);
console.log(result[':Etherparty'].bytecode);
"
```

Compare the output against the on-chain creation bytecode from any of the 3 transactions above.

## Historical Context

Deployer: [0x5947168a79DB294bdA0dB697a2e4ec7Dfb2A0A5E](https://etherscan.io/address/0x5947168a79db294bda0db697a2e4ec7dfb2a0a5e)

The same wallet deployed these 3 Etherparty contracts at blocks 55,345-55,355, then deployed 4 SimpleStorage tutorial contracts at blocks 55,399-55,413 (see [cartoonitunes/simplestorage-verification](https://github.com/cartoonitunes/simplestorage-verification)).

The deployer received 1.182 ETH from a genesis-funded wallet on August 8, 2015 -- the same day as these deployments. The "Etherparty" string embedded in these contracts suggests affiliation with the Etherparty platform, an early Ethereum project from Canada focused on smart contract creation tools. The sequence of deployments (named brand contracts followed by tutorial contracts) suggests a developer testing or demonstrating the platform's capabilities on Frontier Day 1.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) - Public domain.
