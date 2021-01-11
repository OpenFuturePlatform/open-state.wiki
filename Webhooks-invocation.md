### What is webhook invocation?
   Webhook invocation is the URL to which an HTTP request should be sent if this webhook
   wallet participates in a blockchain transaction (E.g fund transfer)

   This architectural decision was made to provide the system with flexibility,
   guarantee of webhook delivery and even load distribution to instances

   Single Responsibility principle states that every object should have one responsibility
   and this responsibility must be completely encapsulated.
   Following this principle, was divided into several processors, each one responsible for its specific task.
   Processors in this contest are jobs that wake up at a certain time and perform a task

   * Blockchain processor
*    Webhook processor
*    Failover processor

### 1. Blockchain processor (Details can be found in the Blockchain tracking section)
 - After the blockchain processor has processed the block and found a transaction 
   in it that involves a wallet in the system, adds to a special queue for webhooks in Redis, 
   which will be further processed by special jobs.
 - The structure of storing webhooks in Redis is as follows
   Since Redis stores data in the form of "key and value" and provides a queue system, we utilize these capabilities

 1. The first queue stores information about the wallet.
 The key will be [queue: webhook], and the value will be a json object that stores the wallet address and blockchain type.
 It would be correct to mention that the values for the key will be unique,
 since this will allow webhooks to be performed for a specific wallet consistently.
 2. And the second queue stores transactions in the wallet, which needs to send a webhook. 
 Ie the key will be [address: type: webhook], and the value is the transaction hash.

### 2. Webhook processor
Webhook processor makes only one webhook invocation for one wallet per time. This job wakes up at certain time with fixed delay after each execution. This way allow to avoid spam and over loading of remote servers and start several instances of Open State to make webhook invocation faster. Logically architecture of webhook invocation can be divided into 2 main parts:
- Webhook queue 
- Webhook invocation 
Webhook invocation algorithm is presented on following diagram:
![Webhook invocation diagram](https://github.com/OpenFuturePlatform/open-state.wiki/images/webhooks_invocation_diagram.png)

### Webhook queue
All detected transactions in blockchain processor are added to webhook queue. Webhook queue is consist from 2 parts:
- **Wallet execution queue** contain set of objects with information about wallet attempts counter and execution timestamp. There is only one such object for wallet in queue. Task in queue can be re-scheduled (changed execution timestamp) or removed if webhooks invocated for all transactions for wallet. Queue is implemented as ZSet in Redis, adding timestamp is used as score 
-** List of transactions ** is created for each wallet in queue. It implemented as list in Redis. All transactions from blockchain processor are added to end of list. Processed transactions are removed from list, processing starts from first record in list.
 
### Webhook invocation 
Webhook invocation processor takes most closest to current timestamp task from webhooks queue and try to execute it. Every task would executed. It would retry task execution if webhook invocation fail. Webhook invocation processor can be configured with following properties:
- **Webhook invocation processor execution delay** - amount of milliseconds between each processor invocation
- **Lock time out** - amount of milliseconds to lock object in wallet queue
- **Short time period attempts count** - max count of attempts for retry webhook invocation in short time period. Delay is equal to number of seconds taken from Fibonachi row for each attempt. Default value is 10 
- **Long time period attempts count** - max count of attempts for retry webhook invocation in long time period. Each attempt would run once per day during specified count of days. Default value is 17. 

Webhook invocation executes as follows:
- Get next task from webhook queue and lock it. If lock filed, it means that task already executed by another process, and WIP try get next task from queue
- Get first record from transactions list associated with current wallet and invoke HTTP request
- If HTTP response is successful (2xx HTTP response code), remove transaction from list. If list become empty, remove wallet from webhook queue and delete associated list of transactions.
- If webhook failed, it would be re-scheduled to execute later after delay. Delay is calculated as follows: fb(n) * second. After reaching short time period attempts count, webhook would re-scheduled to run once per day. After reaching long time period attempts count, webhook invocation would be blocked for wallet
- If all attempts would fail, webhook task would removed from queue, list of transactions for wallet would be moved to special collection in MongoDB. Wallet's transactions would not be processed until webhook url or webhook status would be changed
- Save webhook invocation information to MongoDB (number of attempts, last received HTTP response code, message from remote server and invocation timestamp)
- Remove lock for wallet    


- This job wakes up each at a certain time, takes and removes (poll) transactionally 
value from the queue in Redis (queue: webhook) and
immediately puts it in a special list in Redis with the key[lock: webhook], and value: wallet,
which was taken earlier, the type of blockchain and the current timestamp. This lock is needed so that data is not lost,
since we removed earlier from the queue. And in the event of an error during processing,
to re-queue by Failover processor

- After we have received a wallet from the queue, we perform a cycle,
  until we send all webhooks to this wallet.

- We send webhooks to the wallet sequentially, and if during processing at least one of them is in timeout, 
  or will respond negatively, it will block all others after it.
  In this case, the processor will consider this webhook as a failed one 
  and will re-queue the address of this webhook for reprocessing.
  And will update the following fields for it:
    1. tryCount - the number of attempts to send
    2. lastTryDate - date of the last attempt to send the webhook

- If during the cycle it turns out that this webhook was unsuccessful more than a certain time,
  then we add all webhooks in the queue for the current wallet in Mongo and end the cycle, then clear the Redis.
  And each new attempt to send is different in the interval.
  That is, the time of trying to send between them each time increases in an arithmetic progression.
  To do this, each time we compare lastTryDate and tryCount

- After each cycle, if the sending of the webhook was successful,
  then we remove it from the queue in Redis using the key [address: type: webhook]

- After the end of the cycle, we find [lock: webhook] from Redis at the wallet address and blockchain type and delete,
  so as not to block this wallet and was not mistakenly processed by the Failover processor.

### 3. Failover processor
- This processor is needed in order to periodically check that the Webhook processor has not exceeded the processing time.
- This job works in the following ways:
   Takes an item from the [lock: webhook] queue in Redis, which will already be sorted by date added in descending order.
   Next, it checks that the webhook execution time for this wallet has not exceeded. 
   If so, it will count that the Webhook processor has not processed this webhook 
   and queues it for processing [queue: webhook]
   This processor guarantees delivery if the Webhook processor does not finish processing the webhook.