- Backup the straight lockfile: `mv ~/.emacs.d/straight.lockfile.el ~/.emacs.d/straight.lockfile.el.$(date +%Y-%m-%d).bak`
- Pull the latest version of the package repos: `straight-pull-all`
- Delete package caches:
  - `rm -rf ~/.emacs.d/eln-cache`
  - `find ~/.emacs.d/ -name "*.elc" -type f -delete`
- Restart emacs, let it build everything, fix issues
- Freeze the new versions `straight-freeze-versions`
- For some reason, I also need to open a file that triggers lsp-mode to start and [error out](https://github.com/emacs-lsp/lsp-mode/issues/3577), then restart emacs and open lsp again, and things work 🤷  

If something goes wrong and you need to revert to a previous version:
- Restore the lockfile: `mv ~/.emacs.d/straight.lockfile.el.<DATE>.bak ~/.emacs.d/straight.lockfile.el`
- Rebuild and install those versions: `straight-thaw-versions`