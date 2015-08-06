# [change-message-visibility](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html)

```clojure
(change-message-visibility! queue-url receipt-handle visibility-timeout
  & [opts {:keys [chan close?]}])
```
# [change-message-visibility-batch](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibilityBatch.html)

```clojure
(change-message-visibility-batch! queue-url messages
  & [opts {:keys [chan close?]}])
```

# [list-dead-letter-source-queues](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ListDeadLetterSourceQueues.html)
```clojure
(list-dead-letter-source-queues! queue-url & [opts {:keys [chan close?]}])
```

# [create-queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_CreateQueue.html)

```clojure
(create-queue! queue-name & [{:keys [attrs]} {:keys [chan close?]}])
```

# [delete-message](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html)
```clojure
(delete-message! queue-url receipt-handle & [opts {:keys [chan close?]}])
```

# [delete-message-batch](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessageBatch.html)
```clojure
(delete-message-batch! queue-url messages & [opts {:keys [chan close?]}])
```

# [delete-queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteQueue.html)
```clojure
(delete-queue! queue-url messages & [opts {:keys [chan close?]}])
```

# [get-queue-attributes](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html)
```clojure
(get-queue-attributes! queue-url attrs & [opts {:keys [chan close?]}])
```

# [set-queue-attributes](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html)

```clojure
(set-queue-attributes! queue-url name value & [opts {:keys [chan close?]}])
```

# [get-queue-url](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueUrl.html)
```clojure
(get-queue-url! queue-name
  & [{:keys [queue-owner-aws-account-id]} {:keys [chan close?]}])
```

# [list-queues](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ListQueues.html)
```clojure
(list-queues! & [{:keys [queue-name-prefix]} {:keys [chan close?]}])
```

# [purge-queues](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_PurgeQueues.html)
```clojure
(purge-queue! queue-url & [opts {:keys [chan close?]}])
```

# [add-permission](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_AddPermission.html)
```clojure
(add-permission! queue-url
  & [{:keys [accounts actions label]} {:keys [chan close?]}])
```

# [remove-permission](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_RemovePermission.html)
```clojure
(remove-permission! queue-url label & [opts {:keys [chan close?]}])
```

# [send-message](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html)
```clojure
(send-message! queue-url
  & [{:keys [attrs delay-seconds body]} {:keys [chan close?]}])

```

# [send-message-batch](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessageBatch.html)

```clojure
(send-message-batch! queue-url messages
  & [{:keys [generate-ids]} {:keys [chan close?]}])
```


