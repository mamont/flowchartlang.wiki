### Flow chart

```
Block “Actor”
Link “Actor” -> “Authenticate an incoming message”
Block “Authenticate an incoming message”
Link “Authenticate an incoming message” -> “Incoming messages queue”
Block “Incoming messages queue”
Link “Incoming messages queue” -> “Messages Processor”
Block Condition “Messages Processor”
Link “Messages Processor” if “Message is not valid” -> “Actor” with “Error 400”
Link “Messages Processor” if “Message is valid” -> “Message Sink”
Block “Message Sink”
```

### Flow chart 2