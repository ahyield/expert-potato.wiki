Welcome to the expert-potato chat app.
it's a very simple one followed rails 5 `action cable` new feature..
I did it that way personally as I wanted to test the feature, it was to simple than the old `Faye` server and event machine setup. very straight forward.

## Design
Three models involved:
* User
* Hall
* Message

the `User` model contained one field `username` and the authentication through the Session controller used the username as the `session` token, it worked as a login and usage way, but, of course this is to dump if ever used in the wild. eh ?

the `Hall` acted as a chatroom.

finally, the message that contained the content and references for user and hall.

## Testing
I didn't finished all the tests, but I used MiniTest over Rspec due to simplicity, it's a pure ruby after all.
