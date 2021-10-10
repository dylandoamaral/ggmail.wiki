## What is an account ?

An `Account` is the main entry of GGmail.

## Manage the account session

The first time you want to interact with your gmail account, you will have to create an `Account` object. You will then have to create a session. GGmail provides two ways to manage such a session.

:warning: You can't use Oauth2 for the moment, you have to allow less secure applications at https://myaccount.google.com/lesssecureapps to be able to interact with your gmail account.

### Using login/logout

You can manage a session using `Account.login` and `Account.logout`, you will be able to interact with your gmail account between the two instructions.

```python
from ggmail import Account

account = Account(username="email@gmail.com", password="secret")
account.login()
# Do stuff with it
account.logout()
```

### Using context manager

You can manage a session using python context manager. It is syntactic sugar that will safely close the session when you are done with it.

```python
from ggmail import Account

account = Account(username="email@gmail.com", password="secret")
with account:
  # Do stuff with it
```

## Fetch mailboxes

By default, GGmail will not fetch your mailboxes when you login. However it will, if you attempt to get a mailbox.

You have several ways to get a mailbox, the best ways to retrieve your target mailbox are:

```python
mailboxes = account.mailboxes() # Retrieve all mailboxes
mailboxes = account.customs() # Retrieve all mailboxes that you created

mailbox = account.inbox() # Retrieve your inbox mailbox
mailbox = account.trash() # Retrieve your trash mailbox
mailbox = account.drafts() # Retrieve your mailbox containing draft messages
mailbox = account.important() # Retrieve your mailbox containing important messages based on google algorithm
mailbox = account.sent() # Retrieve your mailbox containing sent messages
mailbox = account.no_select() # Retrieve your mailbox containing no_select messages
mailbox = account.flagged() # Retrieve your mailbox containing starred messages
mailbox = account.all_() # Retrieve your mailbox containing all messages
mailbox = account.junk() # Retrieve your mailbox containing junk messages
```