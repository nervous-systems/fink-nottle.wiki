# Utilities

## queue-size!

```clojure
(queue-size! creds queue-url & [{:keys [chan close?]}])
```
 - Retrieves `:approximate-number-of-messages` attribute

## queue-arn!

```clojure
(queue-arn! creds queue-url & [{:keys [chan close?]}])
```

 - Retrieves `:queue-arn` attribute

## processed!

```clojure
(processed! creds queue-url message & [{:keys [chan close]}])
```

 - Calls [[fink-nottle.sqs#delete-message|delete-message]], but accepts a
   message map, rather than a direct receipt handle.

# SQS API

## [change-message-visibility](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html)

```clojure
(change-message-visibility! creds queue-url receipt-handle visibility-timeout
  & [opts {:keys [chan close?]}])
```
## [change-message-visibility-batch](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibilityBatch.html)

```clojure
(change-message-visibility-batch! creds queue-url messages
  & [opts {:keys [chan close?]}])
```

## [list-dead-letter-source-queues](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ListDeadLetterSourceQueues.html)
```clojure
(list-dead-letter-source-queues! creds queue-url & [opts {:keys [chan close?]}])
```

## [create-queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_CreateQueue.html)

```clojure
(create-queue! creds queue-name & [{:keys [attrs]} {:keys [chan close?]}])
```

## [delete-message](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html)
```clojure
(delete-message! creds queue-url receipt-handle & [opts {:keys [chan close?]}])
```

## [delete-message-batch](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessageBatch.html)
```clojure
(delete-message-batch! creds queue-url messages & [opts {:keys [chan close?]}])
```

## [delete-queue](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteQueue.html)
```clojure
(delete-queue! creds queue-url messages & [opts {:keys [chan close?]}])
```

## [get-queue-attributes](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html)
```clojure
(get-queue-attributes! creds queue-url attrs & [opts {:keys [chan close?]}])
```

## [set-queue-attributes](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SetQueueAttributes.html)

```clojure
(set-queue-attributes! creds queue-url name value & [opts {:keys [chan close?]}])
```

## [get-queue-url](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueUrl.html)
```clojure
(get-queue-url! creds queue-name
  & [{:keys [queue-owner-aws-account-id]} {:keys [chan close?]}])
```

## [list-queues](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ListQueues.html)
```clojure
(list-queues! creds & [{:keys [queue-name-prefix]} {:keys [chan close?]}])
```

## [purge-queues](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_PurgeQueues.html)
```clojure
(purge-queue! creds queue-url & [opts {:keys [chan close?]}])
```

## [add-permission](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_AddPermission.html)
```clojure
(add-permission! creds queue-url
  & [{:keys [accounts actions label]} {:keys [chan close?]}])
```

## [remove-permission](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_RemovePermission.html)
```clojure
(remove-permission! creds queue-url label & [opts {:keys [chan close?]}])
```

## [send-message](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html)
```clojure
(send-message! creds queue-url
  & [{:keys [attrs delay-seconds body]} {:keys [chan close?]}])

```

## [receive-message](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html)

```clojure
(receive-message! creds queue-url
  & [{:keys [maximum wait-seconds visibility-timeout attrs]}
     {:keys [chan close?]}])
```

 - Defaults to returning `:all` attributes.  Per SQS, `:attrs` is either `:all`, or a sequence of attribute names
 - Channel contains a vector of message maps

## [send-message-batch](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessageBatch.html)

```clojure
(send-message-batch! creds queue-url messages
  & [{:keys [generate-ids]} {:keys [chan close?]}])
```


