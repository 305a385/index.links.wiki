# Configuration

## Username
The username effects the page title and the header

- edit `config.php`

- replace "changeme" in `$user='changeme';` with your name

## Icon

The icon effects the favicon and the image besides the header

You have 2 choices to replace it:

- replace `static/images/icon.jpg'` with the icon you want
- the second choice is recommended when you have an image of a different file type:
  - edit `config.php`
  - change `$icon='static/images/icon.jpg';` to `$icon='path/to/your/image';`

## Links

- edit `config.php`
- modify the `$links` array

## Redirect path

You are recommended to leave this as is

In order to change the path for the url shortener (e.g. from `web.site/?to={option}` to `web.site/?goto={option}`) modify the `$redirectPath` variable in `config.php`