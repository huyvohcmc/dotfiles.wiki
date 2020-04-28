To prevent people from accidentally committing under your name:

```sh
# ~/.gitconfig
[include]
  path = ~/.gitconfig.local
```

Where `~/.gitconfig.local` is simply:

```sh
[user]
  name = <your_name>
  email = <your_email>
```

I also use `.gitmessage` as a commit message template for co-author/s:

```sh
# ~/.gitmessage
Co-authored-by: Linus Torvalds <torvalds@transmeta.com>

# ~/.gitconfig
[commit]
  verbose = true
  template = ~/.gitmessage
```