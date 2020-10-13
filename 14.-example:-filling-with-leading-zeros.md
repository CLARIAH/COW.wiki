To expand the string variable `hisco` to 5 digits by adding leading zero's, use:

`"aboutUrl": "hisco-code:{{'%05d'|format(hisco|int)}}"`


A more advanced example, conditional on whether the HISCO has negative values is:

`"aboutUrl": "hisco-code:{% if hisco|int > 0 %}{{'%05d'|format(hisco|int)}}{% else %} hisco {% endif %}"`

