LGC stands for "Limnoria Git Content".

Modifications made to Limnoria code.

As Gribble has been merged into Limnoria, you may also look at [http://sourceforge.net/apps/mediawiki/gribble/index.php?title=Gribble_Project_Git_Repository this page], which lists all modifications made in Gribble (and incorporated into Limnoria).

# Plugins modifications

* [https://github.com/ProgVal/Supybot-fr/commit/1cceeb7ad1ebb5668a269a75f8b38561314c3c66 Fix @String decode utf8 issue]
* _()-ize all strings displayed on IRC (including config)
* Decorate all commands with @i18n.internationalizeDocstring
* Generate messages.pot file, create directory locale/, and put fr.po in it (sometimes, there is also fi.po)
* [https://github.com/ProgVal/Supybot-fr/commit/e4f198ddf7532d575e52b0fda7fb1f6e2f72c2ef Fix in Seen plugin : AssertionError: 'Someone was last seen in #test 0 seconds ago: *** test <test!user@host.domain.tld> has joined #test' does not match 'test has joined']
* [https://github.com/ProgVal/Supybot-fr/commit/6e6fd58ea7061b327e8145f1fa4d43fe3c221a3b RSS: fix encoding problem] (issue with utf8 feeds)
* Status & Web: use %S converter
* [https://github.com/ProgVal/Supybot-fr/commit/c6e54fb1b2eaadb8d04bdf2cf44c4c62cbc9f99d Owner: fix error message when the ImportError comes from the plugin]
* [https://github.com/ProgVal/Limnoria/commit/6c1699583b23f13b5a76f67a597505097df14cc3 Misc: use Limnoria repo to display the latest version]
* [https://github.com/ProgVal/Limnoria/commit/1c07963a90b96ca6e83f30a82071e96e0207e378 Owner: Being ignored for commands flood is now restricted to non-trusted users (instead of non-owners)]

# Core modifications

* _()-ize all strings displayed on IRC (including config)
* Decorate locale-dependant function with @i18n.internationalizeFunction
* Created locale/ directory at root
* Add %S and %v converters
* [https://github.com/ProgVal/Supybot-fr/commit/f2a0b60e797311ada840075541b5d7568e839668 Fix unicode bug]
* [https://github.com/ProgVal/Supybot-fr/commit/96ea659030432e1860f01aafc9dbafc7cd2bba1c Add SSL support for Socket driver]
* [https://github.com/ProgVal/Supybot-fr/commit/a58e2705161cd35d50ce10817d33db25e4c720a7 Fix issue with Pypy]
* [https://github.com/ProgVal/Supybot-fr/commit/4649188b9632bdfeb6c24446104eab3ed9070631 Fix detection of .42 domains]
* [https://github.com/ProgVal/Supybot-fr/commit/65d737873b63edc17086ca69669440b3d7b4c5f7 Add another solution in error message about TypeErrors raised in plugins' __init__()]
* [https://github.com/ProgVal/Limnoria/commit/3e76a72e7c581ad3ec37cd8be31340c2cde958b9 The default ident is now "limnoria" and no more "supybot"]

# Other modifications

* Updated setup.py
* [https://github.com/ProgVal/Supybot-fr/commit/a1f093defcdbbdddf04c4e3203568dcd022b8d39 Ignore vim temporary files]
