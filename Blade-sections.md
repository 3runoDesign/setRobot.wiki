By default we have 3 sections(blade)

`@section('content')`: Destined to the middle of the site
`@section('footer-script')`: Intended for scripts in the footer, if you wanted to run one script per page
`@section('top-style')`: Intended for style at the top, if you wanted to run one style per page.

Can I create others? But of course, if your project needs several other sections just create [@yield](https://laravel.com/docs/5.4/blade#template-inheritance)