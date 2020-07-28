> brew install node
> node -v
//initialize empty directory as node project
> npm init
> npm install -save web3
> start Ganache
// Start nodejs environment
> node 
// query web3.js to check the balance
> let Web3 = require("Web3");
> let web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:7545"));
> web3.eth.getBalance("<your account address>").then(function(result) {
  console.log(result);
})

// send 1 ether from account-1 to account-2
> web3.eth.sendTransaction({from: "<account_address1>", to: "<account_address2>", value: web3.utils.toWei("1", "ether")});






