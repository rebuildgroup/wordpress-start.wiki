## Quick Start Guide

1. Install packages 
2. Add an SVG task to gulp
3. Modify `gulp watch` to inclue SVG assets
4. Setup SVG assets folder and inline file
5. Add inline file to base.php

### Installing packages
`npm i gulp-svgmin --save`
`npm i gulp-svgstore --save`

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