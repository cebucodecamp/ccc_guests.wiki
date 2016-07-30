# Exercises / Examples

## Our examples

* JS
* Ruby: [ccc_demos_ruby](https://github.com/cebucodecamp/ccc_demos_ruby)

## Polyglot — for many languages

Refactoring katas by Emily Bache

* [Gilded Rose](https://github.com/emilybache/GildedRose-Refactoring-Kata)
* [Yatzy](https://github.com/emilybache/Yatzy-Refactoring-Kata)
* [Tennis](https://github.com/emilybache/Tennis-Refactoring-Kata)

## Javascript

Piece of code in [Uppy](https://github.com/transloadit/uppy)

    function getFnName (fn) {
      var f = typeof fn === 'function'
      var s = f && ((fn.name && ['', fn.name]) || fn.toString().match(/function ([^\(]+)/))
      return (!f && 'not a function') || (s && s[1] || 'anonymous')
    }

([Source](https://github.com/transloadit/uppy/blob/800b8f5eaafcd77562e88885f72fbba7ca5ef475/src/core/Utils.js#L109
))

[Advent of Code, Day 2 refactoring by Arnaud LEMAIRE](https://medium.com/software-craftsman/functional-refactoring-in-javascript-c0fe718f4efb#.txbc9fb70), and [uglified by us](https://gist.github.com/mknecht/736fb679d1305cbd2946a87d9d82beac)


## Python

https://github.com/stefanoborini/vai/blob/a199ef22cc696ee90832752e8018cc454db3a839/vai/widgets/CommandBar.py#L52
https://github.com/stefanoborini/vai/blob/master/vai/controllers/CommandBarController.py#L40
https://github.com/marcusbuffett/command-line-chess/blob/master/src/Move.py#L34

Nice self-contained piece of code with basic green-path tests:  https://github.com/shiplu/utils.py



