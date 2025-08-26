# Amazon MQ
- queue for JSM/AMQP/MQTT/OpenWire/STOMP
- for migration (use SNS/SQS for new apps)
- private VPC support only


# SQS
- < 256KB
- visibility timeout
- both producers and consumers can be in ASG
- standard (infinite), FIFO (300/s, 3000/s if batched)
- short/long polling*
- queue policies allow other accounts


# EventBridge
- default event bus - events are JSON
- rules > match event > target
- cron

# Kinesis Data Streams
- Real-time (~200ms)
- 24 hour default hold
- Scales with shards (1MB in/2MB out)
- Records: 1MB

