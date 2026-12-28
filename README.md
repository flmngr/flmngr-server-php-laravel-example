[![Flmngr file manager logo](https://flmngr.com/img/logo/64px/Flmngr.png)](https://flmngr.com)

# Laravel + Flmngr sample

> Example of integrating [Flmngr file manager](https://flmngr.com/doc/install-file-manager-server-php-laravel) into your Laravel app.

Fork this sample and run `php artisan serve` to play with a full featured demo of Flmngr file manager on your Laravel website.

See `routes/web.php` to see how to easily add Flmngr routes using `flmngrRequest(..)` function.

**Hint:** you can fork the sample if starting a new Laravel project where need the Flmngr file manager to be included.


## Link the sample with your API key

Flmngr takes the address of its server from the API key it runs on, so the sample needs a key of your own:

1. Get a free API key in the [Dashboard](https://flmngr.com/dashboard).
2. Open the key's **File manager → Storage** section there and click **Configure** on the **Self-hosted** card. Set **File Manager URL** to `/flmngr` and **Files URL** to `/files/`: the route from `routes/web.php` and the `public/files` directory it manages.
3. Put the key into `public/flmngr-example.js`.

Until you do, the sample runs on the default free key, and the file manager asks for your own key when you open it.


## About Flmngr

[![Flmngr file manager screenshot](https://flmngr.com/img/browsing.jpg)](https://flmngr.com)

[Flmngr file manager](https://flmngr.com) is used to upload and manage files and images. Can be a standalone file manager (React/Angular/etc. or custom JavaScript or TypeScript integrations) or work together with [TinyMCE](https://flmngr.com/doc/install-tinymce-plugin), [CKEditor&nbsp;4](https://flmngr.com/doc/install-ckeditor-plugin), [CKEditor&nbsp;5](https://flmngr.com/doc/install-ckeditor-5-plugin), [N1ED](https://n1ed.com), or any other JS components.


## License of the example

GNU Lesser General Public License v3; see LICENSE.txt