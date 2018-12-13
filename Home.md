Welcome to the screenhole wiki!


## Running `rails console`

Log into Heroku and open the `screenhole-api` app, then click on More -> Run console. Type `rails console` into the box and hit "Run". You're now in the rails console.

## Finding a user

Easiest is by username `User.find_by_username("jacob")`, but you can also find by email `User.find_by(email: "jacob@thinko.com")`

## Reset password

- Run `rails console`
- Find the user and store them in a variable
- Set their `password` and `password_confirmation` fields to a new password
- Save the user. You should see some `UPDATE` SQL commands and no errors
- Tell them to login with the new password you entered and set a new password on settings

```
x = User.find_by_username('jacob')
x.password = "football"
x.password_confirmation = "football"
x.save
```

## Change username

- Run `rails console`
- Find the user and store them in a variable
- Set their `username` to a new username
- Save the user. You should see some `UPDATE` SQL commands and no errors

```
x = User.find_by_username('jacob')
x.username = "jcb"
x.save
```

## Delete a user

- Run `rails console`
- Find the user and observe their user ID
- Destroy the user by ID

Note: be careful with this, as its technically possible to destroy every user. Be sure to call `destroy` and not `delete` since the latter doesn't destroy references (e.g. grabs, comments). When looking up the user, just observe the user ID and enter it manually in the destroy command. That's probably the most foolproof.

```
User.find_by_username('dick')
User.destroy(4) # 4 being whatever the ID returned by the previous command was
```