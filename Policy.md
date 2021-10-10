## What is a policy ?

A `policy` is a rule applied to a mailbox to retrieve a subset of messages.

When you retrieve messages, you don't necessarily want to retrieve all messages. you maybe want to only retrieve messages from a particular person, this is why policies exist. 

## Operation on policy

Policies can be simple (retrieve the messages coming from a particular person) but it can also be more complexe by composing ddifferent policies. GGmail provides a way to write such complexe policies using operator overloading.