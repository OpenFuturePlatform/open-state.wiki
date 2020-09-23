1. What is webhook?
// TODO


    This architectural decision was made to provide the system with flexibility,
    guarantee of webhook delivery and even load distribution to open state servers

    Single Responsibility principle states that every object should have one responsibility
    and this responsibility must be completely encapsulated. Following this principle,


2. Blockchain processor
    - After the blockchain processor has processed the block and found a transaction in it that involves a cough in the system,
    adds to a special queue for webhooks in Redis, which will be further processed by special jobs.
    - The structure of storing webhooks in Redis is as follows
        Since Redis stores data in the form = key and value = and provides a queue system, we utilize these capabilities

        1. The first stage stores information about the wallet.
            The key will be [queue: webhook], and the value will be a json object that stores the wallet address and blockchain type.
            It would be correct to mention that the values ​​for the key will be unique, since this will allow webhooks to be performed for a specific
            wallet consistently.
        2. And the second stage stores transactions in the wallet, which needs to send a webhook. Ie the key will be [address: type: webhook],
            and the value is the transaction hash.

3. Webhook processor
    - This job wakes up each at a certain time, takes and removes (poll) the transactional value from the queue in Redis (queue: webhook) and
    immediately puts it into a special list in Redis with the key [lock: webhook], and in the value the wallet address,
    which was taken earlier, the type of blockchain and the current timestamp.
    - After that, it takes a webhook at the wallet address and blockchain type, and tries to send.

4. FailoverProcessor
