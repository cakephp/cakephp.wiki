As CakePHP 2.x has been in maintenance mode, we will inevitably get users who attempt to contribute new functionality to CakePHP. While pull requests are generally great, CakePHP 2.X is now in maintenance mode, and as such we'll need to close such pull requests. Below is a standard reply which can be used (by the core team) to guide users to understanding the reasoning behind the pull request closure:

```
We have supported 2.x since October 2011 and have [clearly communicated](https://bakery.cakephp.org/2017/07/22/cakephp_2100_released.html) that it will receive only bug and security fixes from June 2017 going forward. We both cannot accept any pull requests or issues which:

- backport 3.x features to 2.x
- add/request new functionality for 2.x

Doing so will unfortunately increase our maintenance overhead. We appreciate your participation in the CakePHP project, but as a group of volunteers contributing their spare time for free there's only so much we can do, and at the moment we are focused on maintaining 3.x and moving towards 4.x.

Thanks for understanding.
```

You can look into [Shim](https://github.com/dereuromark/cakephp-shim/tree/2.x) plugin and backport 3.x functionality there. This will continue to help bridging the two major versions.