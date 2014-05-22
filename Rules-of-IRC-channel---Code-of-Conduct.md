# Rules of the IRC channel / Code of Conduct


## Introduction

### Channels

We have two channels: #limnoria and #limnoria-bots, both hosted at Freenode.

### Operators

Voiced people are contributors to the project, and the only opped user is Limnoria the bot. By the way, its prefix character is @.

## Rules

### Chatting

The most common rules must be followed in the channel:

* No flooding.
* No spam.
* No copyright-violating links or help.
* No misgendering people
    * If you are unsure which pronouns to use, please ask them or use [gender neutral pronouns](http://en.wikipedia.org/wiki/Gender-specific_and_gender-neutral_pronouns#Alternatives_to_generic_he).
    * This also includes words like "guy(s)" or "man" or "bro" and others.
        * Not everyone is a "guy".
        * "But they are gender neutral, look at the dictionary!"
            * Is masculinity / male default gender for everyone? Is it gender neutral? No, it's not, so you shouldn't default to it.
            * "Bro" - It's very unlikely that we are relatives.

Other rules:

* Off-topic talk is mostly tolerated.
* Please do not abuse Limnoria; query it or use #limnoria-bots
* Speak English. French chat is at #supybot-fr
* Respect everyone.
    * Don't be a racist, don't be an ableist, anti-ABGILPQT+ (A*, Bi*, Gay, Intersex. Lesbian, Pan*, Queer, Trans* or any other gender/sexual/romantic orientation), classist, racist, sexist, …
    * If you do not agree with this, #Limnoria isn't the right place for you (and neither is [freenode according to what is off-topic for them.](http://freenode.net/policy.shtml#offtopic))
* Please do not send people private messages without asking
    * Please keep the support requests on channel.
* Please do not address your support questions to specific people. There are many people who most probably can answer to you.
* Please do not ask the same question in multiple Supybot channels at the same time. Many helpers are in more than one channel and it's not fair for them or the other people seeking support.

### Bots

Bots are not allowed in #limnoria. If you want to test your bot or show something to someone, do it in #limnoria-bots.

## Getting help

### General help

* Please give as much information on your issue as possible.
    * If you must paste something that is more than one line, please use [pastebin](http://supybot.aperio.fr/paste/).
        * If you are coding something, please send the full code and not only a snippet.
            * You should also mention where the issue happens.
    * What did you try to do? What happened instead?
    * Which version of Supybot do you have?
        * You can it with the `version` command or if your bot doesn't start, `supybot --version` in the terminal.
    * Which Python version are you using? `version` should show it too or if it doesn't, `python --version` or `pythonX --version` should tell it to you if you know which major version of Python you are using.

### Channel emergencies

* In case there is a troubling user or bot on the channel, you can alert the ops with the alert command. It can also be called in PM. `/msg limnoria channel alert #limnoria <message about what you need help with.>`
    * If you cannot reach any channel op (they all are away or somewhere), you can ask at #freenode. They have been authorized to take action in case of an emergency (`*!*@freenode/staff/*` has the +o flag).
