### What is webhook invocation?

Webhook invocation is the URL to which an HTTP request should be sent if this webhook
wallet participates in a blockchain transaction (E.g fund transfer)

This architectural decision was made to provide the system with flexibility,
guarantee of webhook delivery and even load distribution to instances

Single Responsibility principle states that every object should have one responsibility
and this responsibility must be completely encapsulated.
Following this principle, was divided into several processors, each one responsible for its 
specific task.
Processors in this contest are jobs that wake up at a certain time and perform a task

* Blockchain processor
* Webhook processor
* Failover processor


### Blockchain processor (Details can be found in the Blockchain tracking section)

- After the blockchain processor has processed the block and found a transaction 
in it that involves a wallet in the system, adds to a special queue for webhooks in Redis, 
which will be further processed by special jobs.
- The structure of storing webhooks in Redis is as follows
Since Redis stores data in the form of "key and value" and provides a queue system, we 
utilize these capabilities

1. The first queue stores information about the wallet.
The key will be [queue: webhook], and the value will be a json object that stores the wallet 
address and blockchain type.
It would be correct to mention that the values for the key will be unique,
since this will allow webhooks to be performed for a specific wallet consistently.
2. And the second queue stores transactions in the wallet, which needs to send a webhook. 
Ie the key will be [address: type: webhook], and the value is the transaction hash.


#### Webhook processor

Webhook processor makes only one webhook invocation for one wallet per time. This job wakes up
at certain time with fixed delay after each execution. This way allow to avoid spam and 
overloading of remote servers and start several instances of Open State to make webhook invocation
faster. Logically architecture of webhook invocation can be divided into 2 main parts:
* Webhook queue 
* Webhook invocation 


Webhook invocation algorithm is presented on following diagram:

[[/images/webhooks.png]]


#### Webhook queue

All detected transactions in blockchain processor are added to webhook queue. Webhook queue is 
consist from 2 parts:
- **Wallet execution queue** contain set of objects with information about wallet attempts counter
and execution timestamp. There is only one such object for wallet in queue. Task in queue can be
re-scheduled (changed execution timestamp) or removed if webhooks invocated for all transactions
for wallet. Queue is implemented as ZSet in Redis, adding timestamp is used as score 
- **List of transactions** is created for each wallet in queue. It implemented as list in Redis. 
All transactions from blockchain processor are added to end of list. Processed transactions are
removed from list, processing starts from first record in list.
 

#### Webhook invocation 

Webhook invocation processor takes most closest to current timestamp task from webhooks queue and 
try to execute it. Every task would executed. It would retry task execution if webhook invocation
fail. Webhook invocation processor can be configured with following properties:
- **Webhook invocation processor execution delay** - amount of milliseconds between each 
processor invocation
- **Lock time out** - amount of milliseconds to lock object in wallet queue
- **Short time period attempts count** - max count of attempts for retry webhook invocation in 
short time period. Delay is equal to number of seconds taken from Fibonachi row for each attempt.
Default value is 10 
- **Long time period attempts count** - max count of attempts for retry webhook invocation in 
long time period. Each attempt would run once per day during specified count of days. Default 
value is 17. 

##### Webhook invocation executes as follows:

- Get next task from webhook queue and lock it. If lock filed, it means that task already 
executed by another process, and WIP try get next task from queue
- Get first record from transactions list associated with current wallet and invoke HTTP 
request
- If HTTP response is successful (2xx HTTP response code), remove transaction from list. 
If list become empty, remove wallet from webhook queue and delete associated list of transactions.
- If webhook failed, it would be re-scheduled to execute later after delay. Delay is calculated 
as follows: fb(n) * second. After reaching short time period attempts count, webhook would 
re-scheduled to run once per day. After reaching long time period attempts count, webhook 
invocation would be blocked for wallet
- If all attempts would fail, webhook task would removed from queue, list of transactions for 
wallet would be moved to special collection in MongoDB. Wallet's transactions would not be 
processed until webhook url or webhook status would be changed
- Save webhook invocation information to MongoDB (number of attempts, last received HTTP 
response code, message from remote server and invocation timestamp)
- Remove lock for wallet    

#### Webhook invocation payload

Webhook payload would be send via HTTP POST request and include the following data:
- **blockchain** - Name of blockchain
- **walletAddress** - Address of wallet that received transaction
- **transaction** - information about transaction

Transaction object would include the following data:
- **hah** - transaction hash
- **blockHash** - hash of block
- **blockHeight** - height of block
- **amount** - amount of transaction
- **date** - date of transaction
- **to** -  address of receiver  wallet
- **from** - address of sender wallet

Example of payload:
    
`{
  "blockchain": "Ethereum",
  "walletAddress": "0x9D86b1B2554ec410ecCFfBf111A6994910111340",
  "transaction": {
    "hash": "0x9D86b1B2554ec410ecCFfBf111A6994910111340",
    "blockHash": "0x3aabcf5ca3ec5e459d9aa1314d67c6595beac810",
    "blockHeight": 124414145,
    "amount": 0.314141,
    "date": "2020-01-12T00:22:43.511Z",
    "to": "0x9D86b1B2554ec410ecCFfBf111A6994910111340",
    "from": "0x3aabcf5ca3ec5e459d9aa1314d67c6595beac810"
  }
}`


### Failover processor

- This processor is needed in order to periodically check that the Webhook processor has not exceeded the processing time.
- This job works in the following ways:
Takes an item from the [lock: webhook] queue in Redis, which will already be sorted by date added in descending order.
Next, it checks that the webhook execution time for this wallet has not exceeded. 
If so, it will count that the Webhook processor has not processed this webhook 
and queues it for processing [queue: webhook]
This processor guarantees delivery if the Webhook processor does not finish processing the webhook.
