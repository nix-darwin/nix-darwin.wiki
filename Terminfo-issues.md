If you encounter errors during activation like `tput: unknown terminal "xterm-kitty"` try it from a different terminal or use 

```bash
TERM=xterm-256color sudo /nix/var/nix/profiles/system/activate
``` 
to mitigate that temporarily.

A more suited and permanent solution is to install a more recent [ncurses](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=ncurses) which ships with an updated terminfo db.

Another workaround is to put the following snippet into your darwin-configuration.nix:

```nix
  environment.variables = {
    TERMINFO_DIRS = "${pkgs.kitty.terminfo.outPath}/share/terminfo";
  };
```

## Alacritty
Alacritty [expects](https://github.com/alacritty/alacritty/blob/v0.12.0/alacritty_terminal/src/tty/mod.rs) TERMINFO to present in one of the following locations:
- `$HOME/.terminfo`
- `/etc/terminfo`
- `/lib/terminfo`
- `/usr/share/terminfo`

So you can symlink ncurses to `/etc` for it to get working:

```nix
  environment = {
    etc = {
      terminfo = {
        source = "${pkgs.ncurses}/share/terminfo";
      };
    };

    systemPackages = [
      pkgs.ncurses
    ];
  };
```

## References
See https://github.com/nix-community/home-manager/issues/423 for more details.