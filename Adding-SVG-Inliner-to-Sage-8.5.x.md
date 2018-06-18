## Quick Start Guide

1. Install packages 
2. Include packages in gulpfile
3. Add an SVG task to gulp
4. Add svg task to default gulp task
5. Add svg path to `gulp watch` task
6. Setup SVG source folder and injection file
7. Include output file in base.php

## Usage

- Add SVG to the assets pipeline folder `/wp-content/themes/{theme_name}/assets/svg/`
The filename will become the Inline ID of the SVG (required in step 3).
[ex: /wp-content/themes/wp/assets/svg/logo.svg => id="logo" ]

- run `gulp`, `gulp svg` 
Alternatively you could also use `gulp watch` which will monitor the svg folder for changes.

- Insert the following `<use>` tag in the markup where you would like to dispay the SVG:

`<svg viewBox="0 0 100 100"><use xlink:href="#{inline_id}"></use></svg>`

- Be sure to set a height on the SVG or it will default to 0px (CSS or inline Style)

Example Inline style: `<svg style="height: 100px;" viewBox="0 0 100 100"><use xlink:href="#{inline_id}"></use></svg>`

### Illustrator Export Tips 

Styling

***

You’ll almost always want to choose presentation attributes. If we have an SVG that is black but want it to be white in a hover state, we’ll use CSS to change the color. If the black color is saved as presentation attributes, it’s easier to define that new color because CSS always overwrites presentation attributes.

Decimal

***

2 is usually the best choice for precision and file size.

Responsive

***

By turning off responsive, we are adding a width and height to the base SVG. Luckily, if we also define a width and height in our CSS, it will override what is defined in the SVG itself.



### Installing packages
`npm i gulp-inject --save`

`npm i gulp-svgmin --save`

`npm i gulp-svgstore --save`

## Gulpfile Config

### Include packages
```
var gulpinject   = require('gulp-inject');
var svgstore     = require('gulp-svgstore');
var svgmin       = require('gulp-svgmin');
```

### Default Gulp Task
```
// ### Build
// `gulp build` - Run all the build tasks but don't clean up beforehand.
// Generally you should be running `gulp` instead of `gulp build`.
gulp.task('build', function(callback) {
  runSequence('styles',
              'scripts',
              ['fonts', 'images', 'svg'],
              callback);
});
```

### Gulp SVG task
```
// ### SVG
// `gulp svg` - Compiles, combines, and optimizes SVGs.
gulp.task('svg', function() {
  var svgs = gulp
    .src(path.source + 'svg/*.svg')
    .pipe(svgmin())
    .pipe(svgstore({ inlineSvg:true }));

  function fileContents(filePath, file) {
    return file.contents.toString();
  }

  return gulp
    .src(path.source + 'svg/_svg-library.php')
    .pipe(gulpinject(svgs, {transform: fileContents }))
    .pipe(gulp.dest('templates'));
});
```

### Gulp Watch Task
```
// ### Watch
// `gulp watch` - Use BrowserSync to proxy your dev server and synchronize code
// changes across devices. Specify the hostname of your dev server at
// `manifest.config.devUrl`. When a modification is made to an asset, run the
// build step for that asset and inject the changes into the page.
// See: http://www.browsersync.io
gulp.task('watch', function() {
  browserSync.init({
    files: ['{lib,templates}/**/*.php', '*.php'],
    proxy: config.devUrl,
    snippetOptions: {
      whitelist: ['/wp-admin/admin-ajax.php'],
      blacklist: ['/wp-admin/**']
    }
  });
  gulp.watch([path.source + 'styles/**/*'], ['styles']);
  gulp.watch([path.source + 'scripts/**/*'], ['jshint', 'scripts']);
  gulp.watch([path.source + 'fonts/**/*'], ['fonts']);
  gulp.watch([path.source + 'images/**/*'], ['images']);
  gulp.watch([path.source + 'svg/**/*.svg'], ['svg']);
  gulp.watch(['bower.json', 'assets/manifest.json'], ['build']);
});
```

## SVG Assets
Create a folder named `svg/` inside your `themes/{theme-name}/assets/` folder.  

Inside of this new folder add a php file which will be used to inject the processed svgs for inclusion in the site with the following code:

```
<div style="height:0;width:0;position:absolute;visibility:hidden;display:none;">
    <!-- inject:svg --><!-- endinject -->
</div>
```

_Note: These paths should match the output line in the svg gulp task (ex. `themes/wp/assets/svg/_svg-library.php`)._

### Injection File
The output file `themes/wp/templates/_svg-library.php` needs to be included in your site near the footer.  The suggestions method is to include to `base.php` just before the wp_footer is loaded.

`get_template_part('templates/_svg-library');`

## References & Links
* [gulp-inject](https://www.npmjs.com/package/gulp-inject)
* [gulp-svgmin](https://www.npmjs.com/package/gulp-svgmin)
* [gulp-svgstore](https://www.npmjs.com/package/gulp-svgstore)
* [SVG Symbol - CSS Tricks](https://css-tricks.com/svg-symbol-good-choice-icons/)