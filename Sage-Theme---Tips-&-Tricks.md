## functions.php
Keep the `functions.php` file tidy &amp; clean but moving your hooks into their own files and include them via the `$sage_includes` at the top of the file.

```
$sage_includes = [
  'lib/assets.php',    // Scripts and stylesheets
  'lib/extras.php',    // Custom functions
  'lib/setup.php',     // Theme setup
  'lib/titles.php',    // Page titles
  'lib/wrapper.php',   // Theme wrapper class
  'lib/customizer.php' // Theme customizer
];

foreach ($sage_includes as $file) {
  if (!$filepath = locate_template($file)) {
    trigger_error(sprintf(__('Error locating %s for inclusion', 'sage'), $file), E_USER_ERROR);
  }

  require_once $filepath;
}
unset($file, $filepath);
```

The default Sage theme includes above have various helpful options preconfigured.  Be sure to check out the Sage docs, or just browse around, for further details on them.

Below are a variety of additional files included in the theme `lib/` folder that just need to be enabled:

### Disable Comments - Frontend &amp; Backend
`lib/comments.php`
Just include this file to disable, and hide links to, WP Comments system.

### Load Web Fonts via @font-face - [Web Font Loader](https://github.com/typekit/webfontloader)
`lib/font-loader.php`
Include this file and set your fonts in the options and it will be loaded in the footer of the theme.




