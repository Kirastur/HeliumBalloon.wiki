I don't have a server with thousands of concurrent players, so I don't know how the plugin reacts if a lot of players having a pet at the same time.

The BallooonManager has a scheduler which checks every balloon on every server tick. This could be a problem on large servers. 

We have some ideas for performance improvements and will implement them in a further version (e.g. skipping idle players). If you need them before, please contact us.