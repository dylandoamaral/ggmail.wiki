## What is a message ?

A `Message` is the object representing an email.

## Manage flags of a message

All messages have flags to describe them. As an example if you answer to a message, the message will have the flag `\Answered`.

From a message you can check the presence of a flag, add a flag or remove a flag. Here is the list of possible actions:

```python
message.is_answered() # Check if the message has the flag \Answered
message.answer() # Add the flag \Answered
message.unanswer() # Remove the flag \Answered

message.is_deleted() # Check if the message has the flag \Deleted
message.delete() # Add the flag \Deleted
message.undelete() # Remove the flag \Deleted

message.is_draft() # Check if the message has the flag \Draft
message.draft() # Add the flag \Draft
message.undraft() # Remove the flag \Draft

message.is_starred() # Check if the message has the flag \Flagged
message.star() # Add the flag \Flagged
message.unstar() # Remove the flag \Flagged

message.is_seen() # Check if the message has the flag \Seen
message.seen() # Add the flag \Seen
message.unseen() # Remove the flag \Seen
```