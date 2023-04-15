- Backup the straight lockfile: `mv ~/.emacs.d/straight.lockfile.el ~/.emacs.d/straight.lockfile.el.$(date +%Y-%m-%d).bak`
- Pull the latest version of the package repos: `straight-pull-all`
- Delete package caches:
  - `rm -rf ~/.emacs.d/eln-cache`
  - `find ~/.emacs.d/ -name "*.elc" -type f -delete`
- Restart emacs, let it build everything, fix issues
- Freeze the new versions `straight-freeze-versions`
- For some reason, I also need to open a file that triggers lsp-mode to start and [error out](https://github.com/emacs-lsp/lsp-mode/issues/3577), then restart emacs and open lsp again, and things work 🤷  
  - This diff may be the actual solution:
```diff
diff --git a/clients/lsp-terraform.el b/clients/lsp-terraform.el
index 686a5da61..38745300c 100644
--- a/clients/lsp-terraform.el
+++ b/clients/lsp-terraform.el
@@ -298,7 +298,7 @@ This is a synchronous action."
 (defun construct-tf-package (provider installed-version)
   "Construct `TF-PACKAGE' using PROVIDER and INSTALLED-VERSION."
   (make-tf-package :display-name (lsp-get provider :display_name)
-                   :doc-link (lsp-get provider :docs_link)
+                   :doc-link (lsp-get provider :docs-link)
                    :installed-version installed-version
                    :version-constraint (lsp-get provider :version_constraint)))
 
diff --git a/lsp-protocol.el b/lsp-protocol.el
index 3073e0c31..2c18a8fb8 100644
--- a/lsp-protocol.el
+++ b/lsp-protocol.el
@@ -441,10 +441,10 @@ See `-let' for a description of the destructuring mechanism."
 (lsp-interface (clojure-lsp:TestTreeParams (:uri :tree) nil)
                (clojure-lsp:TestTreeNode (:name :range :nameRange :kind) (:children)))
 
-(lsp-interface (terraform-ls:ModuleCalls (:v :module_calls) nil))
-(lsp-interface (terraform-ls:Module (:name :docs_link :version :source_type :dependent_modules) nil))
-(lsp-interface (terraform-ls:Providers (:v :provider_requirements :installed_providers) nil))
-(lsp-interface (terraform-ls:module.terraform (:v :required_version :discovered_version)))
+(lsp-interface (terraform-ls:ModuleCalls (:v :module-calls) nil))
+(lsp-interface (terraform-ls:Module (:name :docs-link :version :source-type :dependent-modules) nil))
+(lsp-interface (terraform-ls:Providers (:v :provider-requirements :installed-providers) nil))
+(lsp-interface (terraform-ls:module.terraform (:v :required-version :discovered-version)))
```

If something goes wrong and you need to revert to a previous version:
- Restore the lockfile: `mv ~/.emacs.d/straight.lockfile.el.<DATE>.bak ~/.emacs.d/straight.lockfile.el`
- Rebuild and install those versions: `straight-thaw-versions`