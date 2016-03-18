Hi group that's working with us. Here's a tentative plan we've come up with for connecting our servers.

How we'll authenticate our servers to each other:

- Every host creates a user/author for every host that they're inter-operating with. So we'll create a user for you and tell you the username+password, and you'll create a user for us. Then to authenticate we'll just login (with HTTP Basic Auth) using the credentials you give us, and vice versa.

The requirement say:
```
As an author, I want to befriend remote authors
As an author, posts I create be private to my friends
```
so when we're sending requests to each other, we need to identify the local user making the remote request (that way the remote server can check if the requester is a friend of the poster).

To identify which user is making the remote request, we'll use a query parameter `remote`

For example, we'll send
- `GET http://yourhost/author/posts/?remote=http://ourhost/author/uuid`
- to get all posts on your server that our local user "uuid" can see.

Questions/you see a potential problem with this setup/further contact: please email `lglin {at} ualberta.ca` (I'll most likely be implementing this stuff on our end)