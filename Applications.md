### What is application?
Application is the entity that associated with any application (WordPress plugin, third-party apps and etc) that use Open State to track cryptocurrency transactions and receive notifications via webhook invocations.


### How it works?
Applications would use HD wallets (Hierarchical Deterministic Wallets) for payments registration. The main idea is to generate new wallet for every transaction, every payment would be isolated from others but all transactions would belong to main parent wallet. 

Such scheme would allow us easily divide transactions by type (income, outcome and etc), calculate common balance and determine witch order was paid using webhook invocation.

Application entity in Open State would have collection of associated wallets in database. That collection must contain at least 1 wallet.

For security reasons Open State would be used as data storage for applications. Open State would store the following information: 
* Common information about application
* List of associated wallets for every application

