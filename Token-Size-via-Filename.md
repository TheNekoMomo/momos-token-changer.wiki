## Table of Contents

* [Token Size via Filename](#table-of-contents)
    * [Using the Image Filename to set the Dimensions](#using-the-image-filename-to-set-the-dimensions)

## Using the Image Filename to set the Dimensions

You can change the name of the image file to pre-set the size of a token. To do this, image filenames need to follow the format below:

- `name_height(<number>)_width(<number>)_.extension`
    - In order for the height and width parameters to be picked up, each of the parameters need to start and end with an underscore, and numbers must be contained within brackets. Therefore, if you wish to set the width, the name of the file would need to contain: `_width(<number>)_`
    - You can replace `<number>` for a positive (or decimal) number.
    - If you wish to only add the `_height(<number>)_` parameter, the width parameter will automatically use the Prototype Token pre-determined width to complete the missing parameter, and vise-versa, allowing for images to be used with and without parameters.
