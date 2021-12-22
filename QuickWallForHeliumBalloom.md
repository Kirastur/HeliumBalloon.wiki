# Overview
This is a demo howto place and remove Walls on the fly. It creates its own _ConfigWall_ and then uses API _createWall_ and _destroyWall_ to place resp. remove the wall. Then it listens to the _BalloonRefreshAllEvent_ to rebuild the wall if needed.

# Example
To place a wall, enter /quickwallplace X Y Z

To remove the wall, enter /quickwallremove

## SourceCode
The Code is available on Github: https://github.com/Kirastur/QuickWallForHeliumBalloon