# The-One

# Solidity Standard JSON Example

```json
{
  "language": "Solidity",
  "sources": {
    "myFile.sol": {
      "urls": [
        "bzzr://56ab",
        "ipfs://Qma",
        "/tmp/path/to/file.sol"
      ]
    },
    "mortal": {
      "content": "contract mortal { address owner; function kill() public { if (msg.sender == owner) selfdestruct(payable(owner)); } }"
    }
  },
  "settings": {
    "optimizer": {
      "enabled": true,
      "runs": 200
    },
    "evmVersion": "byzantium",
    "metadata": {
      "useLiteralContent": true
    },
    "libraries": {
      "myFile.sol": {
        "MyLib": "0x1234567890123456789012345678901234567890"
      }
    },
    "outputSelection": {
      "*": {
        "*": [
          "metadata",
          "evm.bytecode",
          "evm.bytecode.sourceMap"
        ],
        "": [
          "ast"
        ]
      }
    }
  }
}
```