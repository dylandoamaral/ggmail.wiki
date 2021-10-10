## What is an account

An `Account` is the main entry of GGmail.

## Manage the account session

The first time you want to interact with your gmail account, you will have to create an `Account` object. You will then have to create a session. GGmail provides two ways to manage such a session.

:warning: You can't use Oauth2 for the moment, you have to allow less secure applications at https://myaccount.google.com/lesssecureapps to be able to interact with your gmail account.

### Manage the account session using login/logout

You can manage a session using `Account.login` and `Account.logout`, you will be able to interact with your gmail account between the two instructions.

```python
from ggmail import Account

account = Account(username="email@gmail.com", password="secret")
account.login()
# Do stuff with it
account.logout()
```

### Manage the account session using context manager

You can manage a session using python context manager. It is syntactic sugar that will safely close the session when you are done with it.

```python
from ggmail import Account

account = Account(username="email@gmail.com", password="secret")
with account:
  # Do stuff with it
```
