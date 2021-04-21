### What is application?

Application is the third-party plugins/modules or applications ((WordPress plugin, OpenCart module and etc) that registered in Open Platform and use it features to make cryptocurrency payments and track transactions for wallets.

Application is the entity in Open Platform that associated with copy of third-party application and used to store information about wallets used in that application and send notifications to applications via webhook invocation. 

Application entity would store the following information:
* Common information about registered copy of third-party applications
* List of wallets that associated with application and tracked by Open State
* Webhook information for application (URL, status and so on)



### How it works?

The main idea is in using HD (Hierarchical Deterministic) wallets for making payments in applications. Wallet owner that have master secret would always have access to any wallet that was created from it due to HD wallets private key generation principals.

Each payment (transaction) would made to new wallet that would be dynamically generated using master secret. This way would allow to associate transaction from exact wallet with exact order and make esy process webhook invocation data.

Every transaction would be isolated from another transactions and can be processed separately from others. But all of transactions would belong to secret owner.      
 
Such scheme would allow to divide transactions by type (income, outcome and etc) using wallet indexes in wallets chains, calculate balances and so on. 

There are two ways to implement such feature: client-side (front-end) and back-end implementations.



### Client side implementation

Integrating Open Platform with eCommerce platforms using such way we would move all logic by creating wallets, keys generation and other to client side (front-end). 

Back-end would be used as data storage service and for webhook invocation. The following data would be stored:
* Common application information
* List of HD wallets for tracking transactions
* Wallets private keys as mnemonic phrases (used by PBKDF2 standard implementation)

Back-end side become more secure in this case because it wouldn't store any confidential information that can be used by hackers to get access to wallets.

On client side application would work as follows:

1. After application is installed to eCommerce platform and store owner would authorize there it would create a master wallet and master secret key for it. Wallet address and hash of secret key mnemonic phrase would be sent to Open State and stored there. All confidential data would stay at user and wouldn't be sent to Open State.

2. When customer would try to make payment via application, it would create new HD wallet and generate all necessary data (private/public keys) for it on client side. Newly generated wallet would be added to Open State to start transaction tracking.

3. If new transaction is detected for one of HD wallets, Open State would search master key that generate that wallet and invoke webhook for associated application.

Master wallet owner would have access to all generated HD wallets and coins on it using mnemonic phrase hash for authorization.

Client side application implementation is more secure than back-end because no private data send via network, all calculations are made on client side (in browser) and not send anywhere.



### Back-end implementation

Back-end implementation assume that all features like wallets and keys generation would be implemented on back-end. Such implementation would require to store master secret key on server that increase security risks for users because of hackers attacks. If hacker would have secret key he would have access to all wallets and coins.

Front-end in that case would work as UI for users and send all data for processing to server. It makes much easy to implement front-end because it wouldn't have complex implementation of wallets and key generation logic. 

Back-end implementation would work as follows:

1. User register copy of application in Open Platform and send application data to server.

2. Back-end send internal request to key generation service and receive generated wallet address and private/public keys pair. These information would be stored on server.

3. When customer try to make pay,ent via application it send request to server to create new wallet and private/public keys pair for transaction.

4. Open State begins track transactions for created wallet.

5. Customer make cryptocurrency payment (transaction) using MetaMask browser extension using generated wallet data.

6. Open State receive transaction data and invoke webhook for wallet that associated with application.
 

This way to implement applications is less secure that client side implementation because it requires to store secrets and private keys that can be stolen by hackers and need to be transferred via network.

