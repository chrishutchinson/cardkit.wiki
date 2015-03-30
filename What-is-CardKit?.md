_CardKit_ is a simple to use image creation tool, built for the web.

A [recent report](https://blog.twitter.com/2014/what-fuels-a-tweets-engagement) from Twitter found that tweets with multimedia and images in perform significantly better in terms of retweets when compared to normal tweets. _CardKit_ makes it simple to create visually stunning images for use on social media, with minimal effort, and without the need for complex or expensive image editing software. _CardKit_ only gives you the controls you need and hides the rest.

# Why did we develop CardKit?

Initially _CardKit_ was a fork of Vox Media's [Meme](https://github.com/voxmedia/meme) library, a `canvas` based image editor. Whilst it was good and offered us a great starting point, we quickly came up against a number of issues with _Meme_, particularly around theming and quickly adding multiple elements.

We had a number of different themes to apply to our 'cards', and wanted an easy way to add or remove elements, and tweak the amount of control on a per-element-basis. We based the new _CardKit_ on _[Snap.svg](http://snapsvg.io/)_, a great open source SVG manipulation library. This gave us much more control over every element, and integrating it with _AngularJS_ allowed us to quickly build an interface around our configuration file.

_CardKit_ has gone on to gain additional controls over output scale, dimensions, multiple images, image filters and more. We have been using this version of _CardKit_ in production at The Times and Sunday Times since early 2015, and it has revolutionised the way we create images for use on social media. We are also using it for many other purposes, including templated asset creation for email newsletters.

# Example use

<blockquote class="twitter-tweet" data-partner="tweetdeck"><p>Tim Montgomerie on why the hard-hat chancellor is a friend of the north <a href="http://t.co/53x4uPWAaJ">http://t.co/53x4uPWAaJ</a> <a href="https://twitter.com/hashtag/GE2015?src=hash">#GE2015</a> <a href="http://t.co/1wHdFnVxct">pic.twitter.com/1wHdFnVxct</a></p>&mdash; Red Box (@timesredbox) <a href="https://twitter.com/timesredbox/status/582566705987239937">March 30, 2015</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>