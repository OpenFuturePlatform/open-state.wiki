        // redisTemplate.opsForZSet().rangeByScoreWithScores("", null).blockFirst().
        // {value: Any, score: double}

        /*

        * BlockchainProcessor {block} -> 2: X -> 123, X -> 223, Y -> 321
        + [queue:webhooks] = [X, Y] // set
        + [X:webhooks] = [123, 223]
        + [Y:webhooks] = [321]

         */


        /*

        * WebhookProcessor -> {TX}: X -> lock { value: X, score: now()}
        + [lock:webhook] = [{ value: X, score: timestamp}]
        ! FailoverProcess -> first:[lock:webhook] -> if lock.score > now + TTL: return, else: [queue:webhooks] += X

        - [queue:webhooks] -= X
        [X:webhooks] -= *
        - [lock:webhook]

        Delayed task: https://redislabs.com/ebook/part-2-core-concepts/chapter-6-application-components-in-redis/6-4-task-queues/6-4-2-delayed-tasks/


         */