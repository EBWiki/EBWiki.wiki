BOWiki uses [the carrierwave gem](https://github.com/carrierwaveuploader/carrierwave) for uploading image.  We also use [the carrierwave image optimizer gem](https://github.com/jtescher/carrierwave-imageoptimizer) for optimizing images at the time of upload.

The optimizer gem uses the following utilities for optimizing images that you will need to load on your local machine:
* jpegoptim, which can be installed from [freecode.com](http://freecode.com/projects/jpegoptim)
* OptiPNG, which can be installed from [sourceforge.net](http://optipng.sourceforge.net/)

Or install the utilities via homebrew:
`$ brew install optipng jpegoptim`
