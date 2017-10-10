# V.10 

* The Design System clearly delineated from The Drupal Theme
  * Non-drupal specific
* which is possible by Webpack bundling all non-HTML/Twig assets (sass, javascript, images, icons, fonts)
* Bootstrap 4 integration containing: (https://getbootstrap.com/docs/4.0/examples/)
  * A dozen or more starting patterns in recommended format
  * Twig file with header notes and declaration of vars, Sass file, JS file, MD file
* Style guide step after pages “see northwell / adventist”
* Simpler starting folder structure
  *1. Remove numbers from folders and filenames 
  *2. Able to build utility imports (mixin, sass, fonts, etc.)
  *3. Moving build tools to a tools folder
* All dozen starting patterns are very clearly using accessible techniques
  * Automated accessibility testing of rendered output of said patterns
    * Testing for the basics
    * Look here - https://github.com/pa11y/pa11y
* Multiple clear integrations of the starting patterns into Drupal:
  * All three implementation techniques:
    * Strict “with” passing data object
    * Preprocessing of appropriate drupal hook
    * Custom drupal theme hook
  * Examples:
    * Article teaser using a card
    * Views row using a card
    * Headers and footers in Drupal using various pieces
    * Paragraph examples showing multiple pieces coming together
    * Show a Drupal primary menu using piece from PL
* Totally revamped README.md indicating more HOWTOs
  * Outrigger style docs, readthedocs
  * Lives in separate repository
* Ability to deploy bare minimum assets 
  * No deploying node modules folder to production (Webpack solves this for us)
* All demonstration twig files live in a demo subfolder below the pattern 

