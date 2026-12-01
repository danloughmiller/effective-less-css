#2.0.1
- Fixed saving failing with a 403 after updating when the browser or a CDN still served the 1.x editor script
- The editor scripts are now only loaded on the Effective LessCSS page, so Ace no longer interferes with other plugins' admin scripts

#2.0.0
- Security: saving now requires a logged-in administrator and a valid nonce; the unauthenticated AJAX save endpoint has been removed
- Security: saved LESS is escaped when output in the editor
- Updated less.php compiler from 3.0.0 to 5.5.1
- Breaking: requires PHP 8.1 or newer
- Breaking: division is only evaluated inside parentheses, e.g. `(@width / 2)`
- Updated plugin-update-checker to 4.13
- Release workflow no longer depends on retired GitHub Actions

#1.3
- Saving is now handled via ajax

#1.2
- Minification disabled
- LESS is now saved to a .less file before compile for more robust error reporting
- Updated to newer less compiler

#1.1.2
- No longer creates duplicate zip file


#1.1.0 - 8/19/2020
* Adding autoupdater
* Changelog is now in Markdown
* Added readme file

#1.0.6 - 8/19/2020
* Quotation marks in LESS code no longer produce escaped characters
* Misc bug fixes
* Plugin zip generated in github

#1.0.0 - 8/18/2020
* Initial Release