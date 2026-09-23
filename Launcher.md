> [[Wiki|Home]] ▸ [[Modules]] ▸ **Launcher**

<a name="Launcher"></a>
## Overview

With **Launcher** you can easily navigate to various locations. Launcher is available always in Sitecore context.

You can call Launcher dialog using following keys combination **`Ctrl + Space`**

[![Launcher demo](https://alan-null.github.io/blog/images/posts/sc-ext-1.0.0/launcher1.gif)][ref]

[ref]: https://alan-null.github.io/blog/images/posts/sc-ext-1.0.0/launcher1.gif

You can feel the great power of **Launcher** when you are using it in Content Editor.
Forget about jumping from one tab to another. Use the intelligent *fuzzy* search engine and execute any command from the *Ribbon*.

[![Launcher in Content Editor](https://alan-null.github.io/blog/images/posts/sc-ext-1.0.0/launcher2.gif)][ref2]

[ref2]: https://alan-null.github.io/blog/images/posts/sc-ext-1.0.0/launcher2.gif

> **Information:**
Each command defines whether it can be executed or not.
So on particular page you will see only those commands that can be successfully invoked.

## Modes
**Launcher** can work with two different modes: command and search.

### Command modes
This is default mode. You can invoke commands that are all available in the current context.

> **Information:**
By default each navigation command will be opened in your current window. If you want to open command in new tab, use `Ctrl + Enter` when executing command from Launcher.

### Search mode
If you type # at the beginning you will switch Launcher into instant search mode.
With hash at the beginning you can search through all Sitecore content. Like Sitecore instant search it also accept item ID.

[![Instant Search](https://alan-null.github.io/blog/images/posts/sc-ext-3.0.0/instantSearch.gif)][ref3]

[ref3]: https://alan-null.github.io/blog/images/posts/sc-ext-3.0.0/instantSearch.gif


## Last used commands

Very often I use only a few commands in a short period of time. That's why I decided to expose all previously used commands immediately after Launcher appears.
<a href="/images/posts/sc-ext-3.0.0/lastUsedCommands.gif">
    ![Instant Search](https://alan-null.github.io/blog/images/posts/sc-ext-3.0.0/lastUsedCommands.gif)
</a>
