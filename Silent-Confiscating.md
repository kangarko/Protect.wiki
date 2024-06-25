You can accomplish silent matching of items without actually editing or taking the item away by simply not including an action to take in your rules.:

Example

````
match *
name test
ignore perm we.test
then console lp user {player} permission settemp we.test true 10s
then console say >{player}<
````

This is a filter that may only trigger once per 10s per player that seems to work like I want.