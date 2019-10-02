1. Set `auto.crlf` to `input` (`git config --global auto.crlf input`)
2. Delete everything in your repository folder except .git folder
3. Delete `.git/index`
4. Re-checkout your branch
5. Change the files with fucked up line endings and commit the changes
6. Set `auto.crlf` to `true`
7. Delete everything in your repository folder except the `.git` folder
8. Delete `.git/index`
9. Re-checkout your branch
10. Done

You can open your configuration file with `git config --global --edit`.

----

_Authors: botder, qaisjp_