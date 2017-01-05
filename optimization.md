# Optimization


See: [webpack/docs/wiki/optimization](https://github.com/webpack/docs/wiki/optimization).

Things to try: 

* reducing duplication in bundle + tree shakin
* minification of bundle - getting uglify js errors - cos it doesnt work with es6: see [this issue](https://github.com/mishoo/UglifyJS2/issues/448#issuecomment-245936071) and [this too](https://github.com/joeeames/WebpackFundamentalsCourse/issues/3)
* gzipping of bundle see:  [this gist](https://gist.github.com/edeustace/437ca006d261e57f2d4753060326d512)
* support for externals
* need to try running `npm dedupe`