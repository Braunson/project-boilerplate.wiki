# Code Standards & Style Guide

Laravel follows the [PSR-2: Coding Style Guide](http://www.php-fig.org/psr/psr-2/) and [PSR-4: Autoloader](http://www.php-fig.org/psr/psr-4/) as closely as possible.

### Resources

- [PHP-FIG PSR Standards Cheat Sheet](http://www.cheatography.com/davechild/cheat-sheets/php-fig-psr-standards/)
- [PSR-2: Coding Style Guid](http://www.php-fig.org/psr/psr-2/)
- [PSR-4: Autoloader](http://www.php-fig.org/psr/psr-4/)
- [Laravel 5.5 Style Guide](https://laravel.com/docs/5.5/contributions#coding-style)

------

## [Simple Rules for Simpler Code](https://laracasts.com/series/simple-rules-for-simpler-code/)

- [No Abbreviations](https://laracasts.com/series/simple-rules-for-simpler-code/episodes/1?autoplay=true), any editor worth it's salt will have Auto-complete
- [Don't Use "Else"](https://laracasts.com/series/simple-rules-for-simpler-code/episodes/2?autoplay=true)
- [One Level of Indentation](https://laracasts.com/series/simple-rules-for-simpler-code/episodes/3?autoplay=true)
- [Limit Your Instance Variables](https://laracasts.com/series/simple-rules-for-simpler-code/episodes/4?autoplay=true)
- [Wrap Primitives (Sometimes)](https://laracasts.com/series/simple-rules-for-simpler-code/episodes/5?autoplay=true)

### Documenting The Code

We like to follow the [PHPDoc](http://manual.phpdoc.org/HTMLSmartyConverter/HandS/phpDocumentor/tutorial_phpDocumentor.quickstart.pkg.html) commenting block style.

If you are using the Atom editor, it's highly recommended using this extension [dockblockr](https://github.com/nikhilkalige/docblockr).
If you are using Notepad++, [try this plugin](https://github.com/kapilratnani/DocIt) or [this plugin](https://github.com/dail8859/DoxyIt), neither has been tested.


## Make Sure

This to pay important attention to when developing and refactoring existing code.

- Never EVER EVER, commit directly to the `master` branch.
- Readability is #1, if one can't quickly skim through the code and read it, it needs to change
- Make sure your indenting arrays properly
- Make sure your using space properly, we are not white space poor
- Use proper full PHP tags or blade tags when in blade files
- Indentation in general is super important when skimming, reading both the server side and client side rendered code
- When putting in a PR, regardless of how much code is bring changed please ALWAYS update the PR to include some type of information and a Trello card, if possible fill the entire template out. This way in the future we can look at the PR details to see what was changed and not have to sift through code.