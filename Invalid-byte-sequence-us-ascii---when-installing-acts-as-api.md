When you're getting an error like "Invalid byte sequence us ascii" in the `.gemspec` file when you install acts_as_api, e.g. via Bundler, your server (for example Ubuntu) probably misses UTF-8 locales.

A solution for Ubuntu would be:

```bash
sudo apt-get install language-support-en
```

Here is a Twitter conversation on this topic:

[Part 1](https://twitter.com/#!/fabrik42/status/166508319144550400)
[Part 2](https://twitter.com/_rekado/status/167180828521140224)
[Part 3](https://twitter.com/_rekado/status/167241208597450754)

Hope this helps!

I don't know how often this error occurs, so if you face it, please let me know :)