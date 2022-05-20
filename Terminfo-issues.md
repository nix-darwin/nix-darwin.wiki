If you encounter errors during activation like `tput: unknown terminal "xterm-kitty"` try it from a different terminal or use 

```bash
TERM=xterm-256color sudo /nix/var/nix/profiles/system/activate
``` 
instead to mitigate that temporarily.

A more permanent solution is:

```nix
  environment.variables = {
    TERMINFO_DIRS = "${pkgs.kitty.terminfo.outPath}/share/terminfo";
  };
```

see https://github.com/nix-community/home-manager/issues/423 for more details.