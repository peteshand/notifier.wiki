## Overview

Notifiers are a scalable and lightweight way to listen to changes to an object's value. Essentially they allow you to wrap any Type within a Notifier object and then listen to changes to the value.

Benefits:

* Mantain type safety / type hinting through use of generics.
* Add new fundamental object to build complex systems on top of.
* Removes the need to create getter/setters that check if the value has changed.
* Can act similar to single property Signals.

You can view some examples of notifier usage [here](https://github.com/peteshand/notifier).