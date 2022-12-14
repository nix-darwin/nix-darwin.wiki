If you encounter errors during activation like `tput: unknown terminal "xterm-kitty"` try it from a different terminal or use 

```bash
TERM=xterm-256color sudo /nix/var/nix/profiles/system/activate
``` 
to mitigate that temporarily.

A more suited and permanent solution is to install an more recent [ncurses](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=ncurses) which ships with an updated terminfo db.

Another workaround is to put the following snippet into your darwin-configuration.nix:

```nix
  environment.variables = {
    TERMINFO_DIRS = "${pkgs.kitty.terminfo.outPath}/share/terminfo";
  };
```

see https://github.com/nix-community/home-manager/issues/423 for more details.