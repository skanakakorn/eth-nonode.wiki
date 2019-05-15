If you create a contract that follows this ERC: Token standard 
https://github.com/ethereum/EIPs/issues/20 your contract can be recognized as a token. 
The standard will allow dapps and wallets to handle tokens across multiple interfaces/dapps.

The most important functions are transfer, balanceOf, and the Transfer event.
[Here is a simple implementation of that standard](https://github.com/skanakakorn/eth-nonode/blob/master/token/simple_token.sol)

Other versions of tokens are in "token" directory of the source code repository.

### Exercise
1. Deploy simple_token.sol contract on ropsten network.
2. Add the new token to your MetaMask wallet.
3. Add the new token to your MyCrypto wallet.
4. Ask the person next to you for a wallet address and his token address.
5. Give some tokens to the person next to you.
6. Mint token of belongs to someone else. Does it work or not? Can you tell why?
