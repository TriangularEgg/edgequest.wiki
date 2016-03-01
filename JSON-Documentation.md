# JSON Overview

EdgeQuest uses JSON to store data for monsters, items, and colorschemes. The JSON is easy to modify, and can be tested easily either with the debug consoles for monsters and/or items and also the `CURRENT_THEME` value in `settings.py`.

## Colorschemes

Colorschemes are stored in `json/colors.json` and are interpreted in `settings/colors.py`

Here is an example JSON file for `colors.json`:

`{`

    `"torchlight": {`

        `"highlight": {`

            `"wall": [130, 110, 50],`

            `"ground": [200, 180, 50]`

        `},`

        `"ground": {`

            `"light": [110, 109, 91],`

            `"dark": [33, 33, 33]`

        `},`

        `"wall": {`

            `"light": [128, 127, 98],`

            `"dark": [51, 51, 51]`

        `},`

        `"accent": {`

            `"light": "#e5e297"`

        `}`

    `},`

    `"erroneous": {}`

`}`