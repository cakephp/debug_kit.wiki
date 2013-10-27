A general roadmap for future releases

### 2.2.1

* Bugfixes for the 2.2.x release

### 2.3

* Update look and feel. Something similar to https://github.com/cakephp/debug_kit/pull/57
* Possibly move toolbar history into a SQLite database instead of Cache based.
* Bugfixes

### 3.0

* Update to CakePHP 3.0
* Re-architect toolbar to use a dispatcher filter.
* Don't render full toolbar & all panels in each request. Instead only render the toolbar element. Panel content can be loaded by XHR.
* Add SQLite database for history and panel content.
