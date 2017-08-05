# Blade

<img align="right" height="300" src="https://klocdigitalsolutions.files.wordpress.com/2015/06/laravel-1.png">

SetRobot comes with Blade included, Blade is a simple yet powerful templating engine provided by the Laravel Framework. With it you can create much more than simple views, but complex templates counting on components that can be inherited and used in various views without the use of PHP plan.

The best from Laravel to WordPress!

* Blade can automatically escape you're data with `{{{ $var }}}`.
* Just use `{{ your code }}` and you're ready to go!
* With blade you can extend and include views which is more DRY(Don't Repeat Yourself)
* With blade you can create macro's and view composers

## Sections(blade)

By default we have 3 sections

* `@section('content')`: Destined to the middle of the site
* `@section('footer-script')`: Intended for scripts in the footer, if you wanted to run one script per page
* `@section('top-style')`: Intended for style at the top, if you wanted to run one style per page.

Can I create others? But of course, if your project needs several other sections just create [@yield](https://laravel.com/docs/5.4/blade#template-inheritance)

[Read more](https://laravel.com/docs/5.4/blade)