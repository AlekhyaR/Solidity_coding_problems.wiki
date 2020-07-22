Welcome to the Solidity_coding_problems wiki!

## StopStartUpdateExample Description
* 1. Deploy the Smart Contract using the first account in your account list
* 2. Send 1 Ether to your smart contract
* 3. Select and Copy the second account from your account list
* 4. Try to use the withdraw method using the second account from your account list
* 5. Switch back to your first account
* 6. See if you can withdraw now.
* This time you can see that you can send money from any account. But you can use the withdraw method
* only from the account which deployed the smart contract.
* 7. Pause the Smart contract, if owner is not withdrawing then pause the transaction
* 8. Destroy the smart contract

Mappings and Structs
--------------------
Mappings and structs in solidity => You can understand this concept in ruby as hash map example

In ruby
-------
Declaring hash
hash1 = {189901922901990290 => 2 } // in ruby 189901922901990290 -> address

equivalent code in solidity 
---------------------------
mapping(address => uint) public payment;// in solidity

In ruby
-------
{"a" => {b: "c", d: "e"}}

equivalent code in solidity
---------------------------
struct Balance {
  uint totalBalance;
  uint numPayments;
}

mapping(address => Balance) public balanceReceived;
