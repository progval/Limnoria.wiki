LGC stands for "Limnoria Git Content", a non-exhaustive list of modifications made to Limnoria (it has been named after the "Gribble Git Content", the list of modifications made to Gribble)

As Gribble's features has been merged into Limnoria, you may also look at [this page](https://sourceforge.net/p/gribble/wiki/Gribble_Project_Git_Repository/), which lists all modifications made in Gribble (and merged into Limnoria).


***
This page is no longer updated
***

# Plugins modifications

* Many typo fixes.
* Improved READMEs

### Major features

* Added PluginDownloader plugin.
* [AutoMode: Add support for extra modes.](https://github.com/ProgVal/Limnoria/commit/4eb674843e17a4c4521df5dc75adfd207ace9471)
* [MessageParser: Add support for global triggers.](https://github.com/ProgVal/Limnoria/commit/a565b7f7d7c24c0b18e293be21287fcd534b030e)
* Added NickAuth plugin.
* [Google: Added back a working @translate command.](https://github.com/ProgVal/Limnoria/commit/b2fdf834965674e16579aa1e930266c1d707fdd2)
* Added Aka plugin.
* Rewrote RSS plugin to be more readable

### Bug fixes
* [Fix @String decode utf8 issue](https://github.com/ProgVal/Limnoria/commit/1cceeb7ad1ebb5668a269a75f8b38561314c3c66)
* [Fix in Seen plugin : AssertionError: 'Someone was last seen in #test 0 seconds ago: *** test <test!user@host.domain.tld> has joined #test' does not match 'test has joined'](https://github.com/ProgVal/Limnoria/commit/e4f198ddf7532d575e52b0fda7fb1f6e2f72c2ef)
* [RSS: fix encoding problem (issue with utf8 feeds)](https://github.com/ProgVal/Limnoria/commit/6e6fd58ea7061b327e8145f1fa4d43fe3c221a3b)
* [Owner: fix error message when the ImportError comes from the plugin](https://github.com/ProgVal/Limnoria/commit/c6e54fb1b2eaadb8d04bdf2cf44c4c62cbc9f99d)
* [AutoMode: fix bans](https://github.com/ProgVal/Limnoria/commit/1133b8f5c056405e76e4b8f7a6034d7503e9ce5a) => Has been merged.
* [User: Admins can now see capabilities of other users.](https://github.com/ProgVal/Limnoria/commit/2e0f33f6559d404bab698082954af883d466aa06)
* [Channel: Really deny access to the nicks list.](https://github.com/ProgVal/Limnoria/commit/22eb14711656ebee18c320cfbacbf202bc7d63fc)
* [Web: Fix help for supybot.plugins.Web.nonSnarfingRegexp](https://github.com/ProgVal/Limnoria/commit/3a59601d29fe24e37543f4b2ab08d05f20890087)
* [BadWords: Add support for +h](https://github.com/ProgVal/Limnoria/commit/945b34d5197b93e4a47eae01599fa41ef74cfd14)
* [Web: Fix unicode issue in title snarfer](https://github.com/ProgVal/Limnoria/commit/3579701d2d0461ea9532201f0cb25937e1728c56)
* [Math: Prevent users from using factorial() in @calc](https://github.com/ProgVal/Limnoria/commit/695078edeb91e5ff1eec728fedf0e0c27b55c505)
* [Games: Add halfop support in @roulette](https://github.com/ProgVal/Limnoria/commit/ac3724d32602146cc1026d412efbdadd8e44af9b)
* [Google: Added supybot.plugins.Google.oneToOne](https://github.com/ProgVal/Limnoria/commit/d5f3e1844fca8f3aa71ccf818c014337adc0c913)
* [Karma: Fix @dump](https://github.com/ProgVal/Limnoria/commit/6524dfd8c966cf2ab373631920583b85a7272a30)
* [Misc: Fix ignoring of user flooding with invalid commands in private.](https://github.com/ProgVal/Limnoria/commit/d8df5cc6506aa3de8b57a9054fa55cc94c11096a)
* [Anonymous: Fix use of pipes.](https://github.com/ProgVal/Limnoria/commit/8701002ff93001862b7afd217592cd44943e5a1c) (+ [a fix](https://github.com/ProgVal/Limnoria/commit/bf761f52e4dab3f2f7a3d69560302319f4338613))
* [ChannelStats: Fix bug when conf.supybot.databases.plugins.channelSpecific is true (KeyError in channels list).](https://github.com/ProgVal/Limnoria/commit/115f8001fe14f1d5a5b75ae540958d59a73d2039)
* [RSS: Fix formating if newline character in an entry title.](https://github.com/ProgVal/Limnoria/commit/0537166502d23472072f964030c202946f1219e4)
* [Topic: allow @save to be called even if the bot is not opped.](https://github.com/ProgVal/Limnoria/commit/8095f342503a27176853fe2da2bd4260f986c6ed)
* [Unix: Remove FD leak](https://github.com/ProgVal/Limnoria/commit/bc4cfb96ddf922feaadf0c5da717c70a13ec1e3b)
* [MessageParser: Fix crash if not all captured groups are used](https://github.com/ProgVal/Limnoria/commit/121cc1772eecc055d12cd91c1bef2c3345aa3843)
* [Network: Support multiple 319 answers in @whois](https://github.com/ProgVal/Limnoria/commit/66d0a7acdd1eff78a40a6bfb138f1a4ee905030c)
* [Web: Add support for charrefs.](https://github.com/ProgVal/Limnoria/commit/ba12692fb4334474098930c271d1f73714312dc1)

### Security fixes

* [Web: Prevent memory bomb when calling commands with an URL to a page sending crafted requests.](https://github.com/ProgVal/Limnoria/commit/d8a4ef8421422324bede067d3964b0b7ee60079e) and [a fix](https://github.com/ProgVal/Limnoria/commit/790bda46645925a9d9d99669db63c5b0ec0c94e1)
* [Filter: Prevent infinite loop on characters encoded on more than one byte](https://github.com/ProgVal/Limnoria/commit/0e5694e9c74a809ca74f31e735b9351c03e9336b)
* [String: Fix vulnerability in @soundex](https://github.com/ProgVal/Limnoria/commit/f6209a90c2e720d0e1d1bf78bf8c6196c50693d6)

### Internationalization related
* _()-ize all strings displayed on IRC (including config)
* Decorate all commands with @i18n.internationalizeDocstring
* Generate messages.pot file, create directory locale/, and put fr.po in it (sometimes, there is also fi.po)
* Added command @reloadlocale to Owner

### Improvements
* Status & Web: use %S converter
* [Owner: Being ignored for commands flood is now restricted to non-trusted users (instead of non-owners)](https://github.com/ProgVal/Limnoria/commit/1c07963a90b96ca6e83f30a82071e96e0207e378)
* [Todo: Add allowThirdpartyReader config variable.](https://github.com/ProgVal/Limnoria/commit/a487451cc74fa11d676e2cedc23f931f031c1c49)
* Time: Add @tztime command
* [Later: add @undo command](https://github.com/ProgVal/Limnoria/commit/24aa0b6754b6dda35fe63b70e0a2bc72913c5b0c)
* [Misc: Add --unloaded option.](https://github.com/ProgVal/Limnoria/commit/2f6acdf42f0d4b34f49a6259e4e34bd1f6cbc3e1)
* [Channel: Allow owner to kban ops](https://github.com/ProgVal/Limnoria/commit/c0beda2422a26c0b2ba104e631861dc3e898e631)
* [Admin: Add @clearq command.](https://github.com/ProgVal/Limnoria/commit/c677077a312382dd872fb7eabab7061a261e20ba)
* [Misc: Add @completenick command.](https://github.com/ProgVal/Limnoria/commit/f18850e5f8210ebec6e33db1faf1a4162b875120)
* [Anonymous: Use channel-specific configuration variables.](https://github.com/ProgVal/Limnoria/commit/8add4911f5f6cda1aedd9bc0a5dea9c698bb26d1)
* [Ctcp: Configurable reply to USERINFO](https://github.com/ProgVal/Limnoria/commit/d8ecc7db5f058368db2775708f6e3cb00a48e737)
* [Misc: Add @completenick](https://github.com/ProgVal/Limnoria/commit/f18850e5f8210ebec6e33db1faf1a4162b875120)
* [AutoMode: Add configurable delay](https://github.com/ProgVal/Limnoria/commit/e6032c68bc0e2004f7c0a312216472c87e389747)
* [Unix: Add commands @sysuptime and @sysuname](https://github.com/ProgVal/Limnoria/commit/7de277d0522f18ef70d1fbfb56250d7825af0d4f)
* [RSS: Allow feed entries sorting](https://github.com/ProgVal/Limnoria/commit/2486be44647f0d4a1e0cd5ddcb5d4ce17736f51f)
* Alias: Add support for aliases [with dots](https://github.com/ProgVal/Limnoria/commit/94d09da44acbc90233ca4fb9cf12b62154dd3415) and [with pipes](https://github.com/ProgVal/Limnoria/commit/62d56dee186b1c8df92bb255d4d6b50994ff85ac) in them
* [ShrinkUrl: Add ur1.ca support](https://github.com/ProgVal/Limnoria/commit/24d73eb1f86a6ad006d1e55670105536b367e89b)
* [RSS: Display "nice" error instead of traceback if fetch failed](https://github.com/ProgVal/Limnoria/commit/0c6320e9c1b7c196a37351991d3f1dfade1e1335) and [a fix](https://github.com/ProgVal/Limnoria/commit/ba876d7ddfb526dc982780201ac63cfbf22c7b7d)
* [ShrinkUrl: Implement @expand](https://github.com/ProgVal/Limnoria/commit/e5e2db15b2380047d67fc1c854adc441dc60fd1e)
* [ChannelLogger: Add an on off config option for logging of joins parts and quits](https://github.com/ProgVal/Limnoria/commit/54a6425e553fbe7c7d3943bc31ffb7b2f94b9c35)
* [Channel: Add @iban command.](https://github.com/ProgVal/Limnoria/commit/fe9c28ffa8a420c31c827fbc44a86c99e5f10363)
* [Config: Add @reset command.](https://github.com/ProgVal/Limnoria/commit/0cd7bd857a42ddb94efa0a34803bea52648262c8)
* [Channel: Add support for extended banmasks.](https://github.com/ProgVal/Limnoria/commit/93586d71f405b4de4490f524393ca1c5298ae370)
* [Config: Show the content of the new value of a config var, when it is not compatible with this config type.](https://github.com/ProgVal/Limnoria/commit/ad3f58efc2ac4d05c2a07bde2741ebf21da6a5be)
* [Channel: Add @listbans command](https://github.com/ProgVal/Limnoria/commit/c46602d3f22856dc0b1625b9af607b38f78e97d5)
* [MessageParser: Add supybot.MessageParser.maxTriggers variable.](https://github.com/ProgVal/Limnoria/commit/4069b2eba19f46b7913b446d75e41c4041ba808c)
* [MessageParser: Order @list output with id, instead of random order.](https://github.com/ProgVal/Limnoria/commit/42f5b02d3011d2bf47f587a44453a5295e5e49f0)
* [Karma: Display the new karma when it is updated.](https://github.com/ProgVal/Limnoria/commit/3137db859f0e733a5e44308357db47c8bbcfa609)
* [RSS: add supybot.plugins.RSS.announcementSeparator.](https://github.com/ProgVal/Limnoria/commit/61eb0fd3f82dd1f26d3b9231cb463e6e65b81744)
* [Misc: Add supybot.plugins.Misc.mores.](https://github.com/ProgVal/Limnoria/commit/7a71ecb9f91d96b0d6bb96018f2ab904cba48eb5)
* [Seen: Add supybot.plugins.Seen.showLastMessage.](https://github.com/ProgVal/Limnoria/commit/243cc0b9981cc684cab2c2eaa84172bb583d070b)
* [ChannelLogger: Add capability that disables logging of all messages from a user.](https://github.com/ProgVal/Limnoria/commit/fe540b36201ac144ef6645d79e2553826d80e033)
* [Factoids: Add supybot.plugins.Factoids.requireVoice.](https://github.com/ProgVal/Limnoria/commit/1090c4623ff601cd1f09889c2111dd460c13ffb9)
* [Channel: Log when the bot is kicked.](https://github.com/ProgVal/Limnoria/commit/d0f50fb388c91ecc49eac51b4d07d51409e19a29)
* [Services: Prevent entrymsgs from spamming warnings](https://github.com/ProgVal/Limnoria/commit/b4a63fa89e02319b27794195199999f9b3871884) and [a fix](https://github.com/ProgVal/Limnoria/commit/0f3f6da84344f5e382e07ab1362f4a1f94eec9d7)
* [Conditional: Add --case-insensitive switch to @match.](https://github.com/ProgVal/Limnoria/commit/1e8dddaa6a1725ef05c84d6860b21028fd996690)
* [User: Make arguments handling of '@user hostmask remove' similar to '@user hostmask add' 's](https://github.com/ProgVal/Limnoria/commit/269f22a84b758f86cb2edafc736d890def38a9a7)
* Topic: Add supybot.plugins.Topic.alwaysSetOnJoin : [one](https://github.com/ProgVal/Limnoria/commit/b57be07f1cb374951a4ac3aed6b70ecbe04075aa), [two](https://github.com/ProgVal/Limnoria/commit/410472c3177ca2c85f42d21aec147a1ba2aa2dda), and [three](https://github.com/ProgVal/Limnoria/commit/43f1e5cd248cd0a5c12eeff8b4e55430db249cbc)
* [Format: Add command @stripformatting.](https://github.com/ProgVal/Limnoria/commit/83a2895e18a9360e15da6ad1ea31d2c1cc5889f1)
* [AutoMode: Add “auto*” capabilities to override configuration variables](https://github.com/ProgVal/Limnoria/commit/19066b62a3c923f33dfaaba36c3e8fa140000cdf)
* [Time: Make argument of @at optional](https://github.com/ProgVal/Limnoria/commit/9ff1483da29d1e97c6df708d1d0db1a6daad252f)
* [Seen: Allow wildcards for @seen](https://github.com/ProgVal/Limnoria/commit/38405e8d879400020cf3e299b713a83f139328a5)
* [Network: Add @cmdall command](https://github.com/ProgVal/Limnoria/commit/051b0e899467dd1d2041e7e4c54c3b00b0280056) and [two](https://github.com/ProgVal/Limnoria/commit/974dc00d294b5fe5953224b13cde236b9f61293d) [fixes](https://github.com/ProgVal/Limnoria/commit/b8fa70172a59ef5994d52408cac8fe675e2b40ce)
* [Unix: Add @shell command](https://github.com/ProgVal/Limnoria/commit/322023c0117556099864a82a1513c0c54707b482)
* [Utilities: Add @sort command](https://github.com/ProgVal/Limnoria/commit/bfa45a6da888c66e275a7b9abc99a0a662320387) and [number support](https://github.com/ProgVal/Limnoria/commit/bfb305e2b8cec0523d2f3769b374667d5c7303ef)
* [Filter: Improve speed of @unuid](https://github.com/ProgVal/Limnoria/commit/0888104e28da8f691dddafd3d494df613fa94a87)
* [Unix: Added ping6 commant](https://github.com/ProgVal/Limnoria/commit/3b6ed52ca444f47cb1713160071ac3409ec4b0c8)
* [Misc: add ability to specify custom help string when 'help' is ran without arguments](https://github.com/ProgVal/Limnoria/commit/f5bf5129a94473a88fc139778fb2839e8811b3f4)
* [Network: add 'networks --all' option](https://github.com/ProgVal/Limnoria/commit/0c081b8a3b98edd72b11a1291f10b7ba5d1c21d3)
* [Topic: allow specifying a commalist of topic numbers in 'remove'](https://github.com/ProgVal/Limnoria/commit/e09f2ed81505939ceea21e74da6df62b2f0036cb) and [a fix](https://github.com/ProgVal/Limnoria/commit/465fe857bc6f2c07e3a49532a1259e8e0bb8cfc7)
* [Misc: add 'clearmores' command](https://github.com/ProgVal/Limnoria/commit/b6f798263bfc1ecee2fc6cd59f093a24233ace61)
* Karma: Add an option to only allow nicks.
* [QuoteGrabs: Add say command](https://github.com/ProgVal/Limnoria/commit/75288193ad893f2e7e9c9644bafc96fa35312068)


### Limnoria specifics
* [Misc: use Limnoria repo to display the latest version](https://github.com/ProgVal/Limnoria/commit/6c1699583b23f13b5a76f67a597505097df14cc3)

# Core modifications

### Major features
* Embedded web server (required by some plugins).
* IRCv3.1 and IRCv3.2 support, including SASL
* [Network-specific nick](https://github.com/ProgVal/Limnoria/commit/e253fe1543a50133452648f576be25a027a9226f) and [network-specific ident and username](https://github.com/ProgVal/Limnoria/commit/9d084e2e7035b44306b5534d1ca9e818f4c72827)
* Python 3 support (in addition to Python 2)
* Pypy and Pypy3 support
* [GPG authentication](https://github.com/ProgVal/Limnoria/commit/2d4914bc997a1e28bd98e212e4513183bbf6d474)
* [Try all IP addresses when connecting to a domain with multiple addresses](https://github.com/ProgVal/Limnoria/commit/2016983d3544e827c0cb0192464185ff83f1f7bb)
* [Add certfp support.](https://github.com/ProgVal/Limnoria/commit/e65a722b2f6d09dc082dd7646327b487ac4244b5)

### Bug fixes
* [Fix unicode bug](https://github.com/ProgVal/Limnoria/commit/f2a0b60e797311ada840075541b5d7568e839668)
* [Fix issue with Pypy](https://github.com/ProgVal/Limnoria/commit/a58e2705161cd35d50ce10817d33db25e4c720a7)
* [Fix detection of .42 domains](https://github.com/ProgVal/Limnoria/commit/4649188b9632bdfeb6c24446104eab3ed9070631)
* [Make the 'nick' converter honor supybot.protocols.irc.strictRfc.](https://github.com/ProgVal/Limnoria/commit/570e30f1b7cbba865188ef326872693125fda747)
* [Enforce supybot.protocols.irc.strictRfc in the 'nick' converter](https://github.com/ProgVal/Limnoria/commit/570e30f1b7cbba865188ef326872693125fda747)
* [Allow short banmasks](https://github.com/ProgVal/Limnoria/commit/18b16d84edc6050f282790c5fdcbd8679eb1dc94)
* [Prevent traceback if an IRC server is designated with an IPv6 address](https://github.com/ProgVal/Limnoria/commit/929090c27940879637e9ade5bc4a297cdfa2b177)
* [utils.web.HtmlToText: Convert html entities instead of stripping them.](https://github.com/ProgVal/Limnoria/commit/77f614be869df519c75115a654ed041b295e8bec)
* [Prevent traceback if supybot.replies.genericNoCapability is empty.](https://github.com/ProgVal/Limnoria/commit/13a633eea44743e7fb12cccdd646b54960a7494d)
* [Fix RFC-compliance of privmsgs/notices/kicks/whois/...](https://github.com/ProgVal/Limnoria/commit/574d73c14e177ce03cf9093a038c89fe1c45ecd0)
* [Fix bug that caused commands like '@google google google google translate' to be valid.](https://github.com/ProgVal/Limnoria/commit/1ee8bc3480f99e47e489491af941624842818f1e)
* [utils.str.format: Replace %u with '' instead of '<>' if URL is empty.](https://github.com/ProgVal/Limnoria/commit/8d7b06efd1cd97dba2ec50ed74079055fcd2898f)
* [registry: Make subvalues inherit privacy.](https://github.com/ProgVal/Limnoria/commit/359d3c633d23d9b905f6528ff9fa4f2eccde1222) (used for channel-specific private variables)
* [irclib: Prevent crash if 324 or 329 is not received after any other post-join messages.](https://github.com/ProgVal/Limnoria/commit/677f7fdd6fe4d119aa36a468d856d8957601f456)
* [Socket: Trigger reconnect if socket file number has been set to -1.](https://github.com/ProgVal/Limnoria/commit/9d2c43d2f4e3854156649996275b3ece00ee0497)
* [irclib: Add support for +I and -I modes](https://github.com/ProgVal/Limnoria/commit/ff5d83e7e6b2d7887711cdca801ff4a2f819e18e)
* [Fix invalid commands count](https://github.com/ProgVal/Limnoria/commit/74a36c8cfc45edea6299acfcfcc3d9c31260a14e)
* [Python3.4 compatiblity: [logging library](https://github.com/ProgVal/Limnoria/commit/ad3deb7c21ba156f5c19da32fa642de6a31605ad) and [utils.get.safeEval](https://github.com/ProgVal/Limnoria/commit/28536f05281f643c83c24df81dc222d1bdca9627)
* [Make command renaming persistant](https://github.com/ProgVal/Limnoria/commit/39dad55b6f00e370fb8fad49fb7c2e58325eb8d5)

### Internationalization related
* [Add %v converter to format()](https://github.com/ProgVal/Limnoria/commit/8be4aaeff1fe8759427f24e80e510487c11f1642)
* _()-ize all strings displayed on IRC (including config)
* Decorate locale-dependant function with @i18n.internationalizeFunction
* Created locale/ directory at root
* [Update the wizard to ask for the language](https://github.com/ProgVal/Limnoria/commit/a234b0e92931004308bc04f2be114474119a7cf5)

### Improvements
* [Add %S converter to format()](https://github.com/ProgVal/Limnoria/commit/e556fbde2e1f888ce79b19de30ae7e788ab7d75a) and the %T converter ([one](https://github.com/ProgVal/Limnoria/commit/8b4b45ecf067af5f0049972b193b28accf5e1a2e) and [two](https://github.com/ProgVal/Limnoria/commit/1e050d7fa82e869e084b0369dde5ce8aa38c143a))
* [Add the special value <empty> to nItems()](https://github.com/ProgVal/Limnoria/commit/f3a579f3da26f70239a2e3f2675d12c11ecc2ab4)
* [Add SSL support for Socket driver](https://github.com/ProgVal/Limnoria/commit/96ea659030432e1860f01aafc9dbafc7cd2bba1c)
* [Add another solution in error message about TypeErrors raised in plugins' __init__()](https://github.com/ProgVal/Limnoria/commit/65d737873b63edc17086ca69669440b3d7b4c5f7)
* [Don't tell owner to contact an admin.](https://github.com/ProgVal/Limnoria/commit/693ba6aba08a0a06018adc2e6a50b363deaee7f6)
* [SASL support](https://github.com/ProgVal/Limnoria/commit/e9697ffcf98fd1d0e33bc084d132902aec79b140)
* [Allow logging disabling](https://github.com/ProgVal/Limnoria/commit/a5e8f8ede83073f32156d0a58f0756d728142362)
* [Add the channel name in called-command logs](https://github.com/ProgVal/Limnoria/commit/590a992651fc1bae1b8d0aba16c37b28b47299b9)
* [Add support for network-specific umodes](https://github.com/ProgVal/Limnoria/commit/e3d170d9fed35a4a55e3f959669dcc89973b0b5b)
* [Make supybot.reply.OneToOne channel-specific](https://github.com/ProgVal/Limnoria/commit/fc9daa9953ba7c1a83aa19fea37ac0d800ce67a5)
* [Socks proxy support for Socket driver](https://github.com/ProgVal/Limnoria/commit/156b3d93e148a990b806b1b9ad10c8cb6323586e) and [DNS forwarding](https://github.com/ProgVal/Limnoria/commit/dd37f8dd3f8044e1d7b6e22bbab64059bef15536)
* [Socket driver: Apply supybot.drivers.poll as soon as modified (do not require reconnect).](https://github.com/ProgVal/Limnoria/commit/6b881d6509ee06b90b27d517aae7357b35dcc837)
* [Add support for URLs with authentication.](https://github.com/ProgVal/Limnoria/commit/3a7830097196f3206ceda606d86d551b86e6c59c)
* [Add configuration variable conf.supybot.capabilities.private.](https://github.com/ProgVal/Limnoria/commit/fba70d15bc6a58ae0ca11fc9052069124b09a012)
* [select() support](https://github.com/ProgVal/Limnoria/commit/8cf094a62840df09bda0285be8bb9d262469e2f6)
* [Support for context manager to edit a variable and then reset it](https://github.com/ProgVal/Limnoria/commit/4e8c35dd0c76bdf4b65e942596e68c4e41ae28df)
* [registry.Json config type](https://github.com/ProgVal/Limnoria/commit/d8bd1f6f920fe4d6892206f1b88c57c054fb4a72)
* [Initialize list of bans properly](https://github.com/ProgVal/Limnoria/commit/6a06ca991145d7b02c162e5f06b5520306f15b79)
* [Print extra debug data in the logs.](https://github.com/ProgVal/Limnoria/commit/d753df9d0cf56f7e49ec0c9103407e680ef210fb)
* [Add supybot.abuse.flood.interval.](https://github.com/ProgVal/Limnoria/commit/8f6063135ef09e4190dcde5ddde8a59b1b889c3e)
* Add hasVoice+, hasHalfop+ (and hasOp+) converters to wrap.
* [New syntax for wrap(). Now supports being used as a Python decorator with arguments](https://github.com/ProgVal/Limnoria/commit/66025cf7e412790bc8943f169324f923129e92c2)
* Added supybot.utils.web.get_encoding().
* [schedule: Add the 'count' argument.](https://github.com/ProgVal/Limnoria/commit/6a4750015e7e911db3c7aec8bc0226ca7a7c3853)
* [commands.py: Add heap_size argument to process().](https://github.com/ProgVal/Limnoria/commit/918b8a3c01a2c3ea08becb54b11bd79a07848a42)
* [Add class attribute callbacks.Commands.pre_command_callbacks.](https://github.com/ProgVal/Limnoria/commit/3a5c4c3ddd9e9995c6f2501b44b1b469992b0e31) (used in [RateLimit](https://github.com/ProgVal/Supybot-plugins/blob/master/RateLimit/plugin.py))
* [Add Python version to 'supybot --version' and @version.](https://github.com/ProgVal/Limnoria/commit/b6ea53b07a5019c7b7a770be728552995eba3318) and [a fix](https://github.com/ProgVal/Limnoria/commit/cc9f1f0a2ca60691e45acadfae87f085351397f8)
* [Tell the users to use the list command if they use the help command without any arguments.](https://github.com/ProgVal/Limnoria/commit/2b12a33d82020f0447ccb7b5166d3916930e57a6)
* [Add shortcuts for getopts](https://github.com/ProgVal/Limnoria/commit/54196be5093258f9b91853bb14411ec10fabe45e)
* [Add IPv6 support to vhost binding, and bind vhost for non-IRC connections too](https://github.com/ProgVal/Limnoria/commit/108b0de0d1fe6a8ed3c9759c43c9d701e81efa70)
* [Support for DNS SRV records](https://github.com/ProgVal/Limnoria/commit/dcb25db6e51b033c625fecea684523e223569f7b)
* [Support for reply environments in IrcMsg](https://github.com/ProgVal/Limnoria/commit/30cc4804ebf21fdf454a8d0ae8a9beac73637951) and [two](https://github.com/ProgVal/Limnoria/commit/cab4cb505915c07d1ac1bc9aec7e5c325ef1612e) [fixes](https://github.com/ProgVal/Limnoria/commit/65aed8f7ed4454cffce3d38bdf4391219f80a63b)

### Limnoria specifics
* [The default ident is now "limnoria" and no more "supybot"](https://github.com/ProgVal/Limnoria/commit/3e76a72e7c581ad3ec37cd8be31340c2cde958b9)

# Other modifications

* Updated setup.py
* [Ignore vim temporary files](https://github.com/ProgVal/Limnoria/commit/a1f093defcdbbdddf04c4e3203568dcd022b8d39)
* [supybot-wizard: Suggest most useful plugins when the user want to add plugins en masse.](https://github.com/ProgVal/Limnoria/commit/03cc4c7ab7dbb576298f8896c603f4a937786059)
* [Distutils instead of setuptools](https://github.com/ProgVal/Limnoria/commit/8f8e208072924c362bff717d424609d9bcdcff80) and [a fix](https://github.com/ProgVal/Limnoria/commit/0cb22ce6be5a83df3a9eb561383acd31a478f4fc)
* Gender-neutral pronouns instead of masculine pronouns

***
