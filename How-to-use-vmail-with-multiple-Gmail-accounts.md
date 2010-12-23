You can have vmail use a specific configuration file on startup with the `-c` flag. So to use multiple accounts, just create multiple `vmailrc` config files, e.g.

* `vmailrc-business`
* `vmailrc-personal`

And then start up `vmail` with either of these commands, depending on which account you want to use:

    vmail -c vmailrc-business

    vmail -c vmailrc-personal

Note that you can start up multiple instances of vmail in different terminal windows, each configured with a different Gmail account.

[joefiorin](https://github.com/joefiorini) contributed [a gist][1] to make invoking vmail on different accounts even more concise. (This version assumes you have `rvm`.)

[1]:https://gist.github.com/743626

Someday vmail will be able to switch between multiple Gmail accounts in the same Vim session.