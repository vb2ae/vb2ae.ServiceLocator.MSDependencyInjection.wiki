## When to use a common service locator

You would use a CommonServiceLocator if you are developing a library which needs to create service objects provided by these developers, but you can't anticipate which IoC (Inversion of Control) container each of your users will utilize.

Or you are using a library which requires you to use the common service locator