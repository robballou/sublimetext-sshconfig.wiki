When you open your `~/.ssh/config` file, you may be annoyed to discover no syntax highlighting. We sympathize!

## The Reason

Sublime Text cannot match on the full path to decide whether to activate a syntax definition. Unfortunately, this means that we have to choose between `config` being aggressively assigned to SSH Config (even though files like `.git/config` also exist) or leaving it unconnected.


## The Solutions

There are a few possible ways for you to fix this automatically (i.e. without selecting the syntax each time you open `~/.ssh/config`).


### Use the command palette

If you use the command palette command for **SSH Config: Open SSH Config File**, syntax highlighting will be applied automatically.


### Use a path-aware syntax changer

There are two significant packages that provide customizable rules for setting syntax highlighting.
Both [AutoSetSyntax][] and [ApplySyntax][] have default rules to pick our package where relevant,
but you can add custom rules to extend the patterns.
I've used both, and they're both great.
You can customize their rules as shown in the appendix at the bottom of this page.


### A custom view listener

[@giampaolo wrote some Python][custom-python] to run something like [ApplySyntax][] and [AutoSetSyntax][] do:

```py
import sublime_plugin
import os

class ViewEvents(sublime_plugin.ViewEventListener):
    def on_load(self):
        fname = self.view.file_name()
        no_syntax = (
            fname
            and not os.path.splitext(fname)[1]
            and self.view.syntax().scope == "text.plain"
        )
        if no_syntax:
            if fname.endswith(".ssh/config"):
                # requires: https://github.com/robballou/sublimetext-sshconfig
                syntax = "Packages/SSH Config/SSH Config.sublime-syntax"
                self.view.settings().set("syntax", syntax)
```

### Assign `config` to SSH Config

> [!WARNING]
> Not recommended. This will "steal" the file association from other files named `config`.

Choose "Always open this file extension as..." from the syntax highlighting selection menu.


## Appendix

### Syntax changer package customization

Both [AutoSetSyntax][] and [ApplySyntax][] have default rules to pick our package where relevant,
but you can add custom rules to extend the patterns.

#### [AutoSetSyntax][]

This code sample, saved in *Packages/User/AutoSetSyntax.sublime-settings*,
loosens the filename termination rules to allow, e.g. *~/.ssh/config.bak*:

```jsonc
{
    "user_syntax_rules": [
        {
            "syntaxes": "scope:source.ssh_config",
            "selector": "- source.ssh_config",
            "rules": [
                {
                    "constraint": "path_contains_regex",
                    "args": [
                        "/\\.ssh/config",
                        "/ssh_config($|~|\\.)",
                        "/ssh_config\\.d/.+\\.conf",
                        // Optionally more rules
                    ],
                },
            ],
        },
    ],
}
```

#### [ApplySyntax][]

ApplySyntax has a [documentation site][as-docs]
with explanations of various available rules.

This code sample, saved in *Packages/User/ApplySyntax.sublime-settings*,
loosens the filename termination rules to allow, e.g. *~/.ssh/config.bak*:

```jsonc
{
    "reraise_exceptions": false,
    "add_exts_to_lang_settings": false,

    // Put your custom syntax rules here:
    "syntaxes": [
        {
            "syntax": "SSH Config/syntax/SSH Config",
            "rules": [
                {"globmatch": "**/\\.ssh/config*"},
                {"globmatch": "**/ssh_config*"},
                {"globmatch": "**/ssh_config.d/*.conf*"},
                // Optionally more rules
            ],
        },
    ],
}
```

[applysyntax]: https://packages.sublimetext.io/packages/ApplySyntax
[autosetsyntax]: https://packages.sublimetext.io/packages/AutoSetSyntax
[ass-rule]: https://github.com/jfcherng-sublime/ST-AutoSetSyntax/commit/8de7af533c26802823f2d1790a6439a5fde91224
[custom-python]: https://github.com/robballou/sublimetext-sshconfig/issues/8#issuecomment-1925466267
[as-docs]: https://facelessuser.github.io/ApplySyntax/usage/