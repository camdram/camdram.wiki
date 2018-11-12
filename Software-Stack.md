The 'stack' of software that the Camdram web application is built on, top-down:

1. jQuery, a bunch of other JS libraries and [SCSS][1] to produce a responsive UI. 
2. [Twig][2] template engine to populate the shiny Camdram with content.
3. [Symfony][3] PHP Framework. 
4. Regular open-source LAMP server.

We also operate some internal web tooling with custom modifications (notably our support system) which runs on [Ruby on Rails][4]. In addition to this, we maintain a number of scripts written in a variety of Python, Ruby or pure Bash shell.

[1]: https://sass-lang.com/ "SCSS"
[2]: http://twig.sensiolabs.org/ "Twig"
[3]: http://symfony.com/ "Symfony"
[4]: https://rubyonrails.org "Ruby on Rails"