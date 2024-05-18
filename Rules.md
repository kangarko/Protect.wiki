Protect has a unique way of matching illegal items using rules. Rules are simple operators that can be customized to match unusual items or abnormal quantities of them.

## Rule Files

By default, we copy rules/main.rs file with examples and some preconfigured filters. You can remove this file and make as many .rs files as you wish in the rules/ folder. We will automatically load all of them. This is great for keeping rules organized.

However, do not remove the groups.rs file as it's used for groups, see below.

## Groups

You can bulk the operators above together in groups.rs file. 

In this file, simply create rules using the same operators as above but instead of "match" use `group <name>` to create a rule. Then return back to your rules files and reference to this group using `group <name>`.

That way, you can deal with of 100s rules easily without having to copy-paste operators under every rule.

## Creating A New Rule

We match against material names using [our cross-version compatible name table](https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/remain/CompMaterial.java). This includes legacy versions.

Open rules/main.rs or make a new .rs file there and start creating. Each rule starts with the "match" operator.

> If you are familiar with ChatControl, please know that Protect does not support regular expressions. We use our own fast matcher (see below) for high performance instead.

What comes after the match is the material name. Four different ways of specifying the name are supported:

1. Start your name with * and we will evaluate if the message starts with it, example: *_AXE will match all axes.
2. End it with * and we'll evaluate endings, example DIAMOND_* will match all diamond tools and blocks.
3. Start with " and end with " to evaluate equal, example "DIAMOND" will only match DIAMOND but not DIAMOND_BLOCK.
4. Otherwise we evaluate if message contains the pattern, example GRASS will match GRASS, TALL_GRASS, GRASS_BLOCK etc.

You can use | to separate multiple matches i.e. DIAMOND_*|"GOLDEN_HOE" etc.

````
# Limit diamond and emerald blocks for beginner players to max 1 in their inventory.
match "DIAMOND_BLOCK"|"EMERALD_BLOCK"
name valuable-block-beginner
ignore inventory amount 1
group beginner
````

Use '*' to match everything, example: "match *".

````
# Block too long nbt item tags (use /protect iteminfo to inspect) that
# crash the client and the server.
match *
name nbt-too-long
require tag length 256
then confiscate
````

### Using Regex

If you still want/need to use regex you can prefix your message with "* " and then match normally, i.e. "* ^DIAMOND_(SWORD|HOE)". Please note regex imposes a performance penalty (player inventory is 41 slots big, so each rule needs to be evaluated 41x times and regex is way slower than our own matcher).
