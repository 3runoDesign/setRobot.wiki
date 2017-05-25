## Introduction
In this tutorial we will use [vagrant] (https://www.vagrantup.com/) and [scotch box] (https://box.scotch.io/) via [WP Distillery] (https://github.com/Flurinduerst/WPDistillery), the goal is to introduce you into setRobot so you can create your own projects with it, read on and see how easy it is.

So let's get into the requirements...

### Requirements
* [vagrant](https://www.vagrantup.com/)
* [scotch box](https://box.scotch.io/)
* [WP Distillery](https://github.com/flurinduerst/WPDistillery)

Note: Just to save time and so, we are using scotch box and WP Distillery, but you are free to use any server for development, setRobot does not rely on these dependencies.

### First Steps

1. With vagrant and WPDistillery setup, cd into your wordpress installation themes folder (for this example: "public/wp-content/themes") and run this command to create a new setRobot project, remember to replace "your-theme-name" with your theme's name
```
composer create-project 3runodesign/setrobot your-theme-name dev-master
```
you will be asked for them local dev server url, just replace the default value if your dev url is different.
3. On your setRobot project folder, install setRobot node dependencies with this command
```
yarn
```
4. Login into wordpress and get into the themes sections, you will see setRobot at the list, just enable it

### What we will be building

At this tutorial we will be migrating a html theme into a wordpress theme using setRobot, so get your hot chocolate or juice and let's go together.

### Understanding the folders structure

|-- repositories
    |-- .editorconfig
    |-- .eslintrc
    |-- .gitattributes
    |-- .gitignore
    |-- .travis.yml
    |-- CHANGELOG.md
    |-- LICENSE.md
    |-- README.md
    |-- composer.json
    |-- composer.lock
    |-- package.json
    |-- phpcs.xml
    |-- yarn.lock
    |-- .github
    |   |-- CONTRIBUTING.md
    |   |-- ISSUE_TEMPLATE.md
    |-- app
    |   |-- admin.php
    |   |-- filters.php
    |   |-- helpers.php
    |   |-- setup.php
    |   |-- lib
    |       |-- Sage
    |           |-- Config.php
    |           |-- Container.php
    |           |-- PostCreateProject.php
    |           |-- Assets
    |           |   |-- JsonManifest.php
    |           |   |-- ManifestInterface.php
    |           |-- Template
    |               |-- Blade.php
    |               |-- BladeProvider.php
    |               |-- FileViewFinder.php
    |-- resources
    |   |-- functions.php
    |   |-- index.php
    |   |-- screenshot.png
    |   |-- style.css
    |   |-- assets
    |   |   |-- config.json
    |   |   |-- build
    |   |   |   |-- .eslintrc
    |   |   |   |-- config.js
    |   |   |   |-- public-path.js
    |   |   |   |-- webpack.config.js
    |   |   |   |-- webpack.config.optimize.js
    |   |   |   |-- webpack.config.watch.js
    |   |   |   |-- util
    |   |   |       |-- addHotMiddleware.js
    |   |   |       |-- assetManifestsFormatter.js
    |   |   |-- fonts
    |   |   |   |-- .gitkeep
    |   |   |-- images
    |   |   |   |-- .gitkeep
    |   |   |-- scripts
    |   |   |   |-- customizer.js
    |   |   |   |-- main.js
    |   |   |   |-- routes
    |   |   |   |   |-- about.js
    |   |   |   |   |-- common.js
    |   |   |   |   |-- home.js
    |   |   |   |-- util
    |   |   |       |-- Router.js
    |   |   |       |-- camelCase.js
    |   |   |-- styles
    |   |       |-- main.scss
    |   |       |-- common
    |   |       |   |-- _global.scss
    |   |       |   |-- _variables.scss
    |   |       |-- components
    |   |       |   |-- _buttons.scss
    |   |       |   |-- _comments.scss
    |   |       |   |-- _forms.scss
    |   |       |   |-- _wp-classes.scss
    |   |       |-- layouts
    |   |           |-- _footer.scss
    |   |           |-- _header.scss
    |   |           |-- _pages.scss
    |   |           |-- _posts.scss
    |   |           |-- _sidebar.scss
    |   |           |-- _tinymce.scss
    |   |-- views
    |       |-- 404.blade.php
    |       |-- index.blade.php
    |       |-- page.blade.php
    |       |-- search.blade.php
    |       |-- single.blade.php
    |       |-- template-custom.blade.php
    |       |-- layouts
    |       |   |-- app.blade.php
    |       |-- partials
    |           |-- comments.blade.php
    |           |-- content-page.blade.php
    |           |-- content-search.blade.php
    |           |-- content-single.blade.php
    |           |-- content.blade.php
    |           |-- entry-meta.blade.php
    |           |-- footer.blade.php
    |           |-- head.blade.php
    |           |-- header.blade.php
    |           |-- page-header.blade.php
    |           |-- sidebar.blade.php
    |-- vendor
        |-- autoload.php
        |-- bin
        |   |-- phpcbf
        |   |-- phpcs
        |-- composer
        |   |-- ClassLoader.php
        |   |-- LICENSE
        |   |-- autoload_classmap.php
        |   |-- autoload_files.php
        |   |-- autoload_namespaces.php
        |   |-- autoload_psr4.php
        |   |-- autoload_real.php
        |   |-- autoload_static.php
        |   |-- installed.json
        |   |-- installers
        |       |-- .editorconfig
        |       |-- .gitignore
        |       |-- .travis.yml
        |       |-- LICENSE
        |       |-- README.md
        |       |-- composer.json
        |       |-- phpunit.xml.dist
        |       |-- src
        |       |   |-- bootstrap.php
        |       |   |-- Composer
        |       |       |-- Installers
        |       |           |-- AglInstaller.php
        |       |           |-- AimeosInstaller.php
        |       |           |-- AnnotateCmsInstaller.php
        |       |           |-- AsgardInstaller.php
        |       |           |-- AttogramInstaller.php
        |       |           |-- BaseInstaller.php
        |       |           |-- BitrixInstaller.php
        |       |           |-- BonefishInstaller.php
        |       |           |-- CakePHPInstaller.php
        |       |           |-- ChefInstaller.php
        |       |           |-- ClanCatsFrameworkInstaller.php
        |       |           |-- CockpitInstaller.php
        |       |           |-- CodeIgniterInstaller.php
        |       |           |-- Concrete5Installer.php
        |       |           |-- CraftInstaller.php
        |       |           |-- CroogoInstaller.php
        |       |           |-- DecibelInstaller.php
        |       |           |-- DokuWikiInstaller.php
        |       |           |-- DolibarrInstaller.php
        |       |           |-- DrupalInstaller.php
        |       |           |-- ElggInstaller.php
        |       |           |-- ExpressionEngineInstaller.php
        |       |           |-- FuelInstaller.php
        |       |           |-- FuelphpInstaller.php
        |       |           |-- GravInstaller.php
        |       |           |-- HuradInstaller.php
        |       |           |-- ImageCMSInstaller.php
        |       |           |-- Installer.php
        |       |           |-- JoomlaInstaller.php
        |       |           |-- KirbyInstaller.php
        |       |           |-- KodiCMSInstaller.php
        |       |           |-- KohanaInstaller.php
        |       |           |-- LaravelInstaller.php
        |       |           |-- LithiumInstaller.php
        |       |           |-- MODULEWorkInstaller.php
        |       |           |-- MODXEvoInstaller.php
        |       |           |-- MagentoInstaller.php
        |       |           |-- MakoInstaller.php
        |       |           |-- MauticInstaller.php
        |       |           |-- MediaWikiInstaller.php
        |       |           |-- MicroweberInstaller.php
        |       |           |-- MoodleInstaller.php
        |       |           |-- OctoberInstaller.php
        |       |           |-- OxidInstaller.php
        |       |           |-- PPIInstaller.php
        |       |           |-- PhiftyInstaller.php
        |       |           |-- PhpBBInstaller.php
        |       |           |-- PimcoreInstaller.php
        |       |           |-- PiwikInstaller.php
        |       |           |-- PlentymarketsInstaller.php
        |       |           |-- Plugin.php
        |       |           |-- PrestashopInstaller.php
        |       |           |-- PuppetInstaller.php
        |       |           |-- RadPHPInstaller.php
        |       |           |-- ReIndexInstaller.php
        |       |           |-- RedaxoInstaller.php
        |       |           |-- RoundcubeInstaller.php
        |       |           |-- SMFInstaller.php
        |       |           |-- ShopwareInstaller.php
        |       |           |-- SilverStripeInstaller.php
        |       |           |-- Symfony1Installer.php
        |       |           |-- TYPO3CmsInstaller.php
        |       |           |-- TYPO3FlowInstaller.php
        |       |           |-- TheliaInstaller.php
        |       |           |-- TuskInstaller.php
        |       |           |-- VanillaInstaller.php
        |       |           |-- WHMCSInstaller.php
        |       |           |-- WolfCMSInstaller.php
        |       |           |-- WordPressInstaller.php
        |       |           |-- YawikInstaller.php
        |       |           |-- ZendInstaller.php
        |       |           |-- ZikulaInstaller.php
        |       |-- tests
        |           |-- bootstrap.php
        |           |-- Composer
        |               |-- Installers
        |                   |-- Test
        |                       |-- AsgardInstallerTest.php
        |                       |-- BitrixInstallerTest.php
        |                       |-- CakePHPInstallerTest.php
        |                       |-- CraftInstallerTest.php
        |                       |-- DokuWikiInstallerTest.php
        |                       |-- GravInstallerTest.php
        |                       |-- InstallerTest.php
        |                       |-- MediaWikiInstallerTest.php
        |                       |-- OctoberInstallerTest.php
        |                       |-- PimcoreInstallerTest.php
        |                       |-- PiwikInstallerTest.php
        |                       |-- TestCase.php
        |                       |-- YawikInstallerTest.php
        |-- doctrine
        |   |-- inflector
        |       |-- .gitignore
        |       |-- .travis.yml
        |       |-- LICENSE
        |       |-- README.md
        |       |-- composer.json
        |       |-- phpunit.xml.dist
        |       |-- lib
        |       |   |-- Doctrine
        |       |       |-- Common
        |       |           |-- Inflector
        |       |               |-- Inflector.php
        |       |-- tests
        |           |-- Doctrine
        |               |-- Tests
        |                   |-- DoctrineTestCase.php
        |                   |-- TestInit.php
        |                   |-- Common
        |                       |-- Inflector
        |                           |-- InflectorTest.php
        |-- illuminate
        |   |-- config
        |   |   |-- Repository.php
        |   |   |-- composer.json
        |   |-- container
        |   |   |-- BoundMethod.php
        |   |   |-- Container.php
        |   |   |-- ContextualBindingBuilder.php
        |   |   |-- composer.json
        |   |-- contracts
        |   |   |-- composer.json
        |   |   |-- Auth
        |   |   |   |-- Authenticatable.php
        |   |   |   |-- CanResetPassword.php
        |   |   |   |-- Factory.php
        |   |   |   |-- Guard.php
        |   |   |   |-- PasswordBroker.php
        |   |   |   |-- PasswordBrokerFactory.php
        |   |   |   |-- StatefulGuard.php
        |   |   |   |-- SupportsBasicAuth.php
        |   |   |   |-- UserProvider.php
        |   |   |   |-- Access
        |   |   |       |-- Authorizable.php
        |   |   |       |-- Gate.php
        |   |   |-- Broadcasting
        |   |   |   |-- Broadcaster.php
        |   |   |   |-- Factory.php
        |   |   |   |-- ShouldBroadcast.php
        |   |   |   |-- ShouldBroadcastNow.php
        |   |   |-- Bus
        |   |   |   |-- Dispatcher.php
        |   |   |   |-- QueueingDispatcher.php
        |   |   |-- Cache
        |   |   |   |-- Factory.php
        |   |   |   |-- Repository.php
        |   |   |   |-- Store.php
        |   |   |-- Config
        |   |   |   |-- Repository.php
        |   |   |-- Console
        |   |   |   |-- Application.php
        |   |   |   |-- Kernel.php
        |   |   |-- Container
        |   |   |   |-- BindingResolutionException.php
        |   |   |   |-- Container.php
        |   |   |   |-- ContextualBindingBuilder.php
        |   |   |-- Cookie
        |   |   |   |-- Factory.php
        |   |   |   |-- QueueingFactory.php
        |   |   |-- Database
        |   |   |   |-- ModelIdentifier.php
        |   |   |-- Debug
        |   |   |   |-- ExceptionHandler.php
        |   |   |-- Encryption
        |   |   |   |-- DecryptException.php
        |   |   |   |-- EncryptException.php
        |   |   |   |-- Encrypter.php
        |   |   |-- Events
        |   |   |   |-- Dispatcher.php
        |   |   |-- Filesystem
        |   |   |   |-- Cloud.php
        |   |   |   |-- Factory.php
        |   |   |   |-- FileNotFoundException.php
        |   |   |   |-- Filesystem.php
        |   |   |-- Foundation
        |   |   |   |-- Application.php
        |   |   |-- Hashing
        |   |   |   |-- Hasher.php
        |   |   |-- Http
        |   |   |   |-- Kernel.php
        |   |   |-- Logging
        |   |   |   |-- Log.php
        |   |   |-- Mail
        |   |   |   |-- MailQueue.php
        |   |   |   |-- Mailable.php
        |   |   |   |-- Mailer.php
        |   |   |-- Notifications
        |   |   |   |-- Dispatcher.php
        |   |   |   |-- Factory.php
        |   |   |-- Pagination
        |   |   |   |-- LengthAwarePaginator.php
        |   |   |   |-- Paginator.php
        |   |   |-- Pipeline
        |   |   |   |-- Hub.php
        |   |   |   |-- Pipeline.php
        |   |   |-- Queue
        |   |   |   |-- EntityNotFoundException.php
        |   |   |   |-- EntityResolver.php
        |   |   |   |-- Factory.php
        |   |   |   |-- Job.php
        |   |   |   |-- Monitor.php
        |   |   |   |-- Queue.php
        |   |   |   |-- QueueableCollection.php
        |   |   |   |-- QueueableEntity.php
        |   |   |   |-- ShouldQueue.php
        |   |   |-- Redis
        |   |   |   |-- Factory.php
        |   |   |-- Routing
        |   |   |   |-- BindingRegistrar.php
        |   |   |   |-- Registrar.php
        |   |   |   |-- ResponseFactory.php
        |   |   |   |-- UrlGenerator.php
        |   |   |   |-- UrlRoutable.php
        |   |   |-- Session
        |   |   |   |-- Session.php
        |   |   |-- Support
        |   |   |   |-- Arrayable.php
        |   |   |   |-- Htmlable.php
        |   |   |   |-- Jsonable.php
        |   |   |   |-- MessageBag.php
        |   |   |   |-- MessageProvider.php
        |   |   |   |-- Renderable.php
        |   |   |-- Translation
        |   |   |   |-- Translator.php
        |   |   |-- Validation
        |   |   |   |-- Factory.php
        |   |   |   |-- ValidatesWhenResolved.php
        |   |   |   |-- Validator.php
        |   |   |-- View
        |   |       |-- Factory.php
        |   |       |-- View.php
        |   |-- events
        |   |   |-- CallQueuedHandler.php
        |   |   |-- CallQueuedListener.php
        |   |   |-- Dispatcher.php
        |   |   |-- EventServiceProvider.php
        |   |   |-- composer.json
        |   |-- filesystem
        |   |   |-- Filesystem.php
        |   |   |-- FilesystemAdapter.php
        |   |   |-- FilesystemManager.php
        |   |   |-- FilesystemServiceProvider.php
        |   |   |-- composer.json
        |   |-- support
        |   |   |-- AggregateServiceProvider.php
        |   |   |-- Arr.php
        |   |   |-- Collection.php
        |   |   |-- Composer.php
        |   |   |-- Fluent.php
        |   |   |-- HigherOrderCollectionProxy.php
        |   |   |-- HtmlString.php
        |   |   |-- Manager.php
        |   |   |-- MessageBag.php
        |   |   |-- NamespacedItemResolver.php
        |   |   |-- Pluralizer.php
        |   |   |-- ServiceProvider.php
        |   |   |-- Str.php
        |   |   |-- ViewErrorBag.php
        |   |   |-- composer.json
        |   |   |-- helpers.php
        |   |   |-- Debug
        |   |   |   |-- Dumper.php
        |   |   |   |-- HtmlDumper.php
        |   |   |-- Facades
        |   |   |   |-- App.php
        |   |   |   |-- Artisan.php
        |   |   |   |-- Auth.php
        |   |   |   |-- Blade.php
        |   |   |   |-- Broadcast.php
        |   |   |   |-- Bus.php
        |   |   |   |-- Cache.php
        |   |   |   |-- Config.php
        |   |   |   |-- Cookie.php
        |   |   |   |-- Crypt.php
        |   |   |   |-- DB.php
        |   |   |   |-- Event.php
        |   |   |   |-- Facade.php
        |   |   |   |-- File.php
        |   |   |   |-- Gate.php
        |   |   |   |-- Hash.php
        |   |   |   |-- Input.php
        |   |   |   |-- Lang.php
        |   |   |   |-- Log.php
        |   |   |   |-- Mail.php
        |   |   |   |-- Notification.php
        |   |   |   |-- Password.php
        |   |   |   |-- Queue.php
        |   |   |   |-- Redirect.php
        |   |   |   |-- Redis.php
        |   |   |   |-- Request.php
        |   |   |   |-- Response.php
        |   |   |   |-- Route.php
        |   |   |   |-- Schema.php
        |   |   |   |-- Session.php
        |   |   |   |-- Storage.php
        |   |   |   |-- URL.php
        |   |   |   |-- Validator.php
        |   |   |   |-- View.php
        |   |   |-- Testing
        |   |   |   |-- Fakes
        |   |   |       |-- BusFake.php
        |   |   |       |-- EventFake.php
        |   |   |       |-- MailFake.php
        |   |   |       |-- NotificationFake.php
        |   |   |       |-- PendingMailFake.php
        |   |   |       |-- QueueFake.php
        |   |   |-- Traits
        |   |       |-- CapsuleManagerTrait.php
        |   |       |-- Macroable.php
        |   |-- view
        |       |-- Factory.php
        |       |-- FileViewFinder.php
        |       |-- View.php
        |       |-- ViewFinderInterface.php
        |       |-- ViewName.php
        |       |-- ViewServiceProvider.php
        |       |-- composer.json
        |       |-- Compilers
        |       |   |-- BladeCompiler.php
        |       |   |-- Compiler.php
        |       |   |-- CompilerInterface.php
        |       |   |-- Concerns
        |       |       |-- CompilesAuthorizations.php
        |       |       |-- CompilesComments.php
        |       |       |-- CompilesComponents.php
        |       |       |-- CompilesConditionals.php
        |       |       |-- CompilesEchos.php
        |       |       |-- CompilesIncludes.php
        |       |       |-- CompilesInjections.php
        |       |       |-- CompilesLayouts.php
        |       |       |-- CompilesLoops.php
        |       |       |-- CompilesRawPhp.php
        |       |       |-- CompilesStacks.php
        |       |       |-- CompilesTranslations.php
        |       |-- Concerns
        |       |   |-- ManagesComponents.php
        |       |   |-- ManagesEvents.php
        |       |   |-- ManagesLayouts.php
        |       |   |-- ManagesLoops.php
        |       |   |-- ManagesStacks.php
        |       |   |-- ManagesTranslations.php
        |       |-- Engines
        |       |   |-- CompilerEngine.php
        |       |   |-- Engine.php
        |       |   |-- EngineInterface.php
        |       |   |-- EngineResolver.php
        |       |   |-- FileEngine.php
        |       |   |-- PhpEngine.php
        |       |-- Middleware
        |           |-- ShareErrorsFromSession.php
        |-- paragonie
        |   |-- random_compat
        |       |-- LICENSE
        |       |-- build-phar.sh
        |       |-- composer.json
        |       |-- psalm-autoload.php
        |       |-- psalm.xml
        |       |-- dist
        |       |   |-- random_compat.phar.pubkey
        |       |   |-- random_compat.phar.pubkey.asc
        |       |-- lib
        |       |   |-- byte_safe_strings.php
        |       |   |-- cast_to_int.php
        |       |   |-- error_polyfill.php
        |       |   |-- random.php
        |       |   |-- random_bytes_com_dotnet.php
        |       |   |-- random_bytes_dev_urandom.php
        |       |   |-- random_bytes_libsodium.php
        |       |   |-- random_bytes_libsodium_legacy.php
        |       |   |-- random_bytes_mcrypt.php
        |       |   |-- random_int.php
        |       |-- other
        |           |-- build_phar.php
        |-- psr
        |   |-- log
        |       |-- .gitignore
        |       |-- LICENSE
        |       |-- README.md
        |       |-- composer.json
        |       |-- Psr
        |           |-- Log
        |               |-- AbstractLogger.php
        |               |-- InvalidArgumentException.php
        |               |-- LogLevel.php
        |               |-- LoggerAwareInterface.php
        |               |-- LoggerAwareTrait.php
        |               |-- LoggerInterface.php
        |               |-- LoggerTrait.php
        |               |-- NullLogger.php
        |               |-- Test
        |                   |-- LoggerInterfaceTest.php
        |-- squizlabs
        |   |-- php_codesniffer
        |       |-- .gitattributes
        |       |-- .gitignore
        |       |-- CONTRIBUTING.md
        |       |-- CodeSniffer.conf.dist
        |       |-- CodeSniffer.php
        |       |-- README.md
        |       |-- composer.json
        |       |-- licence.txt
        |       |-- phpcs.xml.dist
        |       |-- CodeSniffer
        |       |   |-- CLI.php
        |       |   |-- Exception.php
        |       |   |-- File.php
        |       |   |-- Fixer.php
        |       |   |-- Report.php
        |       |   |-- Reporting.php
        |       |   |-- Sniff.php
        |       |   |-- Tokens.php
        |       |   |-- DocGenerators
        |       |   |   |-- Generator.php
        |       |   |   |-- HTML.php
        |       |   |   |-- Markdown.php
        |       |   |   |-- Text.php
        |       |   |-- Reports
        |       |   |   |-- Cbf.php
        |       |   |   |-- Checkstyle.php
        |       |   |   |-- Csv.php
        |       |   |   |-- Diff.php
        |       |   |   |-- Emacs.php
        |       |   |   |-- Full.php
        |       |   |   |-- Gitblame.php
        |       |   |   |-- Hgblame.php
        |       |   |   |-- Info.php
        |       |   |   |-- Json.php
        |       |   |   |-- Junit.php
        |       |   |   |-- Notifysend.php
        |       |   |   |-- Source.php
        |       |   |   |-- Summary.php
        |       |   |   |-- Svnblame.php
        |       |   |   |-- VersionControl.php
        |       |   |   |-- Xml.php
        |       |   |-- Standards
        |       |   |   |-- AbstractPatternSniff.php
        |       |   |   |-- AbstractScopeSniff.php
        |       |   |   |-- AbstractVariableSniff.php
        |       |   |   |-- IncorrectPatternException.php
        |       |   |   |-- Generic
        |       |   |   |   |-- ruleset.xml
        |       |   |   |   |-- Docs
        |       |   |   |   |   |-- Classes
        |       |   |   |   |   |   |-- DuplicateClassNameStandard.xml
        |       |   |   |   |   |   |-- OpeningBraceSameLineStandard.xml
        |       |   |   |   |   |-- CodeAnalysis
        |       |   |   |   |   |   |-- EmptyStatementStandard.xml
        |       |   |   |   |   |   |-- ForLoopShouldBeWhileLoopStandard.xml
        |       |   |   |   |   |   |-- ForLoopWithTestFunctionCallStandard.xml
        |       |   |   |   |   |   |-- JumbledIncrementerStandard.xml
        |       |   |   |   |   |   |-- UnconditionalIfStatementStandard.xml
        |       |   |   |   |   |   |-- UnnecessaryFinalModifierStandard.xml
        |       |   |   |   |   |   |-- UnusedFunctionParameterStandard.xml
        |       |   |   |   |   |   |-- UselessOverridingMethodStandard.xml
        |       |   |   |   |   |-- Commenting
        |       |   |   |   |   |   |-- FixmeStandard.xml
        |       |   |   |   |   |   |-- TodoStandard.xml
        |       |   |   |   |   |-- ControlStructures
        |       |   |   |   |   |   |-- InlineControlStructureStandard.xml
        |       |   |   |   |   |-- Debug
        |       |   |   |   |   |   |-- CSSLintStandard.xml
        |       |   |   |   |   |   |-- ClosureLinterStandard.xml
        |       |   |   |   |   |   |-- JSHintStandard.xml
        |       |   |   |   |   |-- Files
        |       |   |   |   |   |   |-- ByteOrderMarkStandard.xml
        |       |   |   |   |   |   |-- EndFileNewlineStandard.xml
        |       |   |   |   |   |   |-- EndFileNoNewlineStandard.xml
        |       |   |   |   |   |   |-- InlineHTMLStandard.xml
        |       |   |   |   |   |   |-- LineEndingsStandard.xml
        |       |   |   |   |   |   |-- LineLengthStandard.xml
        |       |   |   |   |   |   |-- LowercasedFilenameStandard.xml
        |       |   |   |   |   |   |-- OneClassPerFileStandard.xml
        |       |   |   |   |   |   |-- OneInterfacePerFileStandard.xml
        |       |   |   |   |   |-- Formatting
        |       |   |   |   |   |   |-- DisallowMultipleStatementsStandard.xml
        |       |   |   |   |   |   |-- MultipleStatementAlignmentStandard.xml
        |       |   |   |   |   |   |-- NoSpaceAfterCastStandard.xml
        |       |   |   |   |   |   |-- SpaceAfterCastStandard.xml
        |       |   |   |   |   |-- Functions
        |       |   |   |   |   |   |-- CallTimePassByReferenceStandard.xml
        |       |   |   |   |   |   |-- FunctionCallArgumentSpacingStandard.xml
        |       |   |   |   |   |   |-- OpeningFunctionBraceBsdAllmanStandard.xml
        |       |   |   |   |   |   |-- OpeningFunctionBraceKernighanRitchieStandard.xml
        |       |   |   |   |   |-- Metrics
        |       |   |   |   |   |   |-- CyclomaticComplexityStandard.xml
        |       |   |   |   |   |   |-- NestingLevelStandard.xml
        |       |   |   |   |   |-- NamingConventions
        |       |   |   |   |   |   |-- CamelCapsFunctionNameStandard.xml
        |       |   |   |   |   |   |-- ConstructorNameStandard.xml
        |       |   |   |   |   |   |-- UpperCaseConstantNameStandard.xml
        |       |   |   |   |   |-- PHP
        |       |   |   |   |   |   |-- BacktickOperatorStandard.xml
        |       |   |   |   |   |   |-- CharacterBeforePHPOpeningTagStandard.xml
        |       |   |   |   |   |   |-- ClosingPHPTagStandard.xml
        |       |   |   |   |   |   |-- DeprecatedFunctionsStandard.xml
        |       |   |   |   |   |   |-- DisallowAlternativePHPTagsStandard.xml
        |       |   |   |   |   |   |-- DisallowShortOpenTagStandard.xml
        |       |   |   |   |   |   |-- ForbiddenFunctionsStandard.xml
        |       |   |   |   |   |   |-- LowerCaseConstantStandard.xml
        |       |   |   |   |   |   |-- LowerCaseKeywordStandard.xml
        |       |   |   |   |   |   |-- NoSilencedErrorsStandard.xml
        |       |   |   |   |   |   |-- SAPIUsageStandard.xml
        |       |   |   |   |   |   |-- UpperCaseConstantStandard.xml
        |       |   |   |   |   |-- Strings
        |       |   |   |   |   |   |-- UnnecessaryStringConcatStandard.xml
        |       |   |   |   |   |-- VersionControl
        |       |   |   |   |   |   |-- SubversionPropertiesStandard.xml
        |       |   |   |   |   |-- WhiteSpace
        |       |   |   |   |       |-- DisallowSpaceIndentStandard.xml
        |       |   |   |   |       |-- DisallowTabIndentStandard.xml
        |       |   |   |   |       |-- ScopeIndentStandard.xml
        |       |   |   |   |-- Sniffs
        |       |   |   |       |-- Arrays
        |       |   |   |       |   |-- DisallowLongArraySyntaxSniff.php
        |       |   |   |       |   |-- DisallowShortArraySyntaxSniff.php
        |       |   |   |       |-- Classes
        |       |   |   |       |   |-- DuplicateClassNameSniff.php
        |       |   |   |       |   |-- OpeningBraceSameLineSniff.php
        |       |   |   |       |-- CodeAnalysis
        |       |   |   |       |   |-- EmptyStatementSniff.php
        |       |   |   |       |   |-- ForLoopShouldBeWhileLoopSniff.php
        |       |   |   |       |   |-- ForLoopWithTestFunctionCallSniff.php
        |       |   |   |       |   |-- JumbledIncrementerSniff.php
        |       |   |   |       |   |-- UnconditionalIfStatementSniff.php
        |       |   |   |       |   |-- UnnecessaryFinalModifierSniff.php
        |       |   |   |       |   |-- UnusedFunctionParameterSniff.php
        |       |   |   |       |   |-- UselessOverridingMethodSniff.php
        |       |   |   |       |-- Commenting
        |       |   |   |       |   |-- DocCommentSniff.php
        |       |   |   |       |   |-- FixmeSniff.php
        |       |   |   |       |   |-- TodoSniff.php
        |       |   |   |       |-- ControlStructures
        |       |   |   |       |   |-- InlineControlStructureSniff.php
        |       |   |   |       |-- Debug
        |       |   |   |       |   |-- CSSLintSniff.php
        |       |   |   |       |   |-- ClosureLinterSniff.php
        |       |   |   |       |   |-- JSHintSniff.php
        |       |   |   |       |-- Files
        |       |   |   |       |   |-- ByteOrderMarkSniff.php
        |       |   |   |       |   |-- EndFileNewlineSniff.php
        |       |   |   |       |   |-- EndFileNoNewlineSniff.php
        |       |   |   |       |   |-- InlineHTMLSniff.php
        |       |   |   |       |   |-- LineEndingsSniff.php
        |       |   |   |       |   |-- LineLengthSniff.php
        |       |   |   |       |   |-- LowercasedFilenameSniff.php
        |       |   |   |       |   |-- OneClassPerFileSniff.php
        |       |   |   |       |   |-- OneInterfacePerFileSniff.php
        |       |   |   |       |   |-- OneTraitPerFileSniff.php
        |       |   |   |       |-- Formatting
        |       |   |   |       |   |-- DisallowMultipleStatementsSniff.php
        |       |   |   |       |   |-- MultipleStatementAlignmentSniff.php
        |       |   |   |       |   |-- NoSpaceAfterCastSniff.php
        |       |   |   |       |   |-- SpaceAfterCastSniff.php
        |       |   |   |       |   |-- SpaceAfterNotSniff.php
        |       |   |   |       |-- Functions
        |       |   |   |       |   |-- CallTimePassByReferenceSniff.php
        |       |   |   |       |   |-- FunctionCallArgumentSpacingSniff.php
        |       |   |   |       |   |-- OpeningFunctionBraceBsdAllmanSniff.php
        |       |   |   |       |   |-- OpeningFunctionBraceKernighanRitchieSniff.php
        |       |   |   |       |-- Metrics
        |       |   |   |       |   |-- CyclomaticComplexitySniff.php
        |       |   |   |       |   |-- NestingLevelSniff.php
        |       |   |   |       |-- NamingConventions
        |       |   |   |       |   |-- CamelCapsFunctionNameSniff.php
        |       |   |   |       |   |-- ConstructorNameSniff.php
        |       |   |   |       |   |-- UpperCaseConstantNameSniff.php
        |       |   |   |       |-- PHP
        |       |   |   |       |   |-- BacktickOperatorSniff.php
        |       |   |   |       |   |-- CharacterBeforePHPOpeningTagSniff.php
        |       |   |   |       |   |-- ClosingPHPTagSniff.php
        |       |   |   |       |   |-- DeprecatedFunctionsSniff.php
        |       |   |   |       |   |-- DisallowAlternativePHPTagsSniff.php
        |       |   |   |       |   |-- DisallowShortOpenTagSniff.php
        |       |   |   |       |   |-- ForbiddenFunctionsSniff.php
        |       |   |   |       |   |-- LowerCaseConstantSniff.php
        |       |   |   |       |   |-- LowerCaseKeywordSniff.php
        |       |   |   |       |   |-- NoSilencedErrorsSniff.php
        |       |   |   |       |   |-- SAPIUsageSniff.php
        |       |   |   |       |   |-- SyntaxSniff.php
        |       |   |   |       |   |-- UpperCaseConstantSniff.php
        |       |   |   |       |-- Strings
        |       |   |   |       |   |-- UnnecessaryStringConcatSniff.php
        |       |   |   |       |-- VersionControl
        |       |   |   |       |   |-- SubversionPropertiesSniff.php
        |       |   |   |       |-- WhiteSpace
        |       |   |   |           |-- DisallowSpaceIndentSniff.php
        |       |   |   |           |-- DisallowTabIndentSniff.php
        |       |   |   |           |-- ScopeIndentSniff.php
        |       |   |   |-- MySource
        |       |   |   |   |-- ruleset.xml
        |       |   |   |   |-- Sniffs
        |       |   |   |       |-- CSS
        |       |   |   |       |   |-- BrowserSpecificStylesSniff.php
        |       |   |   |       |-- Channels
        |       |   |   |       |   |-- DisallowSelfActionsSniff.php
        |       |   |   |       |   |-- IncludeOwnSystemSniff.php
        |       |   |   |       |   |-- IncludeSystemSniff.php
        |       |   |   |       |   |-- UnusedSystemSniff.php
        |       |   |   |       |-- Commenting
        |       |   |   |       |   |-- FunctionCommentSniff.php
        |       |   |   |       |-- Debug
        |       |   |   |       |   |-- DebugCodeSniff.php
        |       |   |   |       |   |-- FirebugConsoleSniff.php
        |       |   |   |       |-- Objects
        |       |   |   |       |   |-- AssignThisSniff.php
        |       |   |   |       |   |-- CreateWidgetTypeCallbackSniff.php
        |       |   |   |       |   |-- DisallowNewWidgetSniff.php
        |       |   |   |       |-- PHP
        |       |   |   |       |   |-- AjaxNullComparisonSniff.php
        |       |   |   |       |   |-- EvalObjectFactorySniff.php
        |       |   |   |       |   |-- GetRequestDataSniff.php
        |       |   |   |       |   |-- ReturnFunctionValueSniff.php
        |       |   |   |       |-- Strings
        |       |   |   |           |-- JoinStringsSniff.php
        |       |   |   |-- PEAR
        |       |   |   |   |-- ruleset.xml
        |       |   |   |   |-- Docs
        |       |   |   |   |   |-- Classes
        |       |   |   |   |   |   |-- ClassDeclarationStandard.xml
        |       |   |   |   |   |-- Commenting
        |       |   |   |   |   |   |-- ClassCommentStandard.xml
        |       |   |   |   |   |   |-- FileCommentStandard.xml
        |       |   |   |   |   |   |-- FunctionCommentStandard.xml
        |       |   |   |   |   |   |-- InlineCommentStandard.xml
        |       |   |   |   |   |-- ControlStructures
        |       |   |   |   |   |   |-- ControlSignatureStandard.xml
        |       |   |   |   |   |   |-- MultiLineConditionStandard.xml
        |       |   |   |   |   |-- Files
        |       |   |   |   |   |   |-- IncludingFileStandard.xml
        |       |   |   |   |   |   |-- LineLengthStandard.xml
        |       |   |   |   |   |-- Formatting
        |       |   |   |   |   |   |-- MultiLineAssignmentStandard.xml
        |       |   |   |   |   |-- Functions
        |       |   |   |   |   |   |-- FunctionCallSignatureStandard.xml
        |       |   |   |   |   |   |-- FunctionDeclarationStandard.xml
        |       |   |   |   |   |   |-- ValidDefaultValueStandard.xml
        |       |   |   |   |   |-- NamingConventions
        |       |   |   |   |   |   |-- ValidClassNameStandard.xml
        |       |   |   |   |   |   |-- ValidFunctionNameStandard.xml
        |       |   |   |   |   |   |-- ValidVariableNameStandard.xml
        |       |   |   |   |   |-- WhiteSpace
        |       |   |   |   |       |-- ObjectOperatorIndentStandard.xml
        |       |   |   |   |       |-- ScopeClosingBraceStandard.xml
        |       |   |   |   |       |-- ScopeIndentStandard.xml
        |       |   |   |   |-- Sniffs
        |       |   |   |       |-- Classes
        |       |   |   |       |   |-- ClassDeclarationSniff.php
        |       |   |   |       |-- Commenting
        |       |   |   |       |   |-- ClassCommentSniff.php
        |       |   |   |       |   |-- FileCommentSniff.php
        |       |   |   |       |   |-- FunctionCommentSniff.php
        |       |   |   |       |   |-- InlineCommentSniff.php
        |       |   |   |       |-- ControlStructures
        |       |   |   |       |   |-- ControlSignatureSniff.php
        |       |   |   |       |   |-- MultiLineConditionSniff.php
        |       |   |   |       |-- Files
        |       |   |   |       |   |-- IncludingFileSniff.php
        |       |   |   |       |-- Formatting
        |       |   |   |       |   |-- MultiLineAssignmentSniff.php
        |       |   |   |       |-- Functions
        |       |   |   |       |   |-- FunctionCallSignatureSniff.php
        |       |   |   |       |   |-- FunctionDeclarationSniff.php
        |       |   |   |       |   |-- ValidDefaultValueSniff.php
        |       |   |   |       |-- NamingConventions
        |       |   |   |       |   |-- ValidClassNameSniff.php
        |       |   |   |       |   |-- ValidFunctionNameSniff.php
        |       |   |   |       |   |-- ValidVariableNameSniff.php
        |       |   |   |       |-- WhiteSpace
        |       |   |   |           |-- ObjectOperatorIndentSniff.php
        |       |   |   |           |-- ScopeClosingBraceSniff.php
        |       |   |   |           |-- ScopeIndentSniff.php
        |       |   |   |-- PHPCS
        |       |   |   |   |-- ruleset.xml
        |       |   |   |-- PSR1
        |       |   |   |   |-- ruleset.xml
        |       |   |   |   |-- Docs
        |       |   |   |   |   |-- Classes
        |       |   |   |   |   |   |-- ClassDeclarationStandard.xml
        |       |   |   |   |   |-- Files
        |       |   |   |   |       |-- SideEffectsStandard.xml
        |       |   |   |   |-- Sniffs
        |       |   |   |       |-- Classes
        |       |   |   |       |   |-- ClassDeclarationSniff.php
        |       |   |   |       |-- Files
        |       |   |   |       |   |-- SideEffectsSniff.php
        |       |   |   |       |-- Methods
        |       |   |   |           |-- CamelCapsMethodNameSniff.php
        |       |   |   |-- PSR2
        |       |   |   |   |-- ruleset.xml
        |       |   |   |   |-- Docs
        |       |   |   |   |   |-- Classes
        |       |   |   |   |   |   |-- ClassDeclarationStandard.xml
        |       |   |   |   |   |   |-- PropertyDeclarationStandard.xml
        |       |   |   |   |   |-- ControlStructures
        |       |   |   |   |   |   |-- ControlStructureSpacingStandard.xml
        |       |   |   |   |   |   |-- ElseIfDeclarationStandard.xml
        |       |   |   |   |   |   |-- SwitchDeclarationStandard.xml
        |       |   |   |   |   |-- Files
        |       |   |   |   |   |   |-- EndFileNewlineStandard.xml
        |       |   |   |   |   |-- Methods
        |       |   |   |   |   |   |-- MethodDeclarationStandard.xml
        |       |   |   |   |   |-- Namespaces
        |       |   |   |   |       |-- NamespaceDeclarationStandard.xml
        |       |   |   |   |       |-- UseDeclarationStandard.xml
        |       |   |   |   |-- Sniffs
        |       |   |   |       |-- Classes
        |       |   |   |       |   |-- ClassDeclarationSniff.php
        |       |   |   |       |   |-- PropertyDeclarationSniff.php
        |       |   |   |       |-- ControlStructures
        |       |   |   |       |   |-- ControlStructureSpacingSniff.php
        |       |   |   |       |   |-- ElseIfDeclarationSniff.php
        |       |   |   |       |   |-- SwitchDeclarationSniff.php
        |       |   |   |       |-- Files
        |       |   |   |       |   |-- ClosingTagSniff.php
        |       |   |   |       |   |-- EndFileNewlineSniff.php
        |       |   |   |       |-- Methods
        |       |   |   |       |   |-- FunctionCallSignatureSniff.php
        |       |   |   |       |   |-- FunctionClosingBraceSniff.php
        |       |   |   |       |   |-- MethodDeclarationSniff.php
        |       |   |   |       |-- Namespaces
        |       |   |   |           |-- NamespaceDeclarationSniff.php
        |       |   |   |           |-- UseDeclarationSniff.php
        |       |   |   |-- Squiz
        |       |   |   |   |-- ruleset.xml
        |       |   |   |   |-- Docs
        |       |   |   |   |   |-- Arrays
        |       |   |   |   |   |   |-- ArrayBracketSpacingStandard.xml
        |       |   |   |   |   |   |-- ArrayDeclarationStandard.xml
        |       |   |   |   |   |-- Classes
        |       |   |   |   |   |   |-- LowercaseClassKeywordsStandard.xml
        |       |   |   |   |   |   |-- SelfMemberReferenceStandard.xml
        |       |   |   |   |   |-- Commenting
        |       |   |   |   |   |   |-- DocCommentAlignmentStandard.xml
        |       |   |   |   |   |   |-- FunctionCommentThrowTagStandard.xml
        |       |   |   |   |   |-- ControlStructures
        |       |   |   |   |   |   |-- ForEachLoopDeclarationStandard.xml
        |       |   |   |   |   |   |-- ForLoopDeclarationStandard.xml
        |       |   |   |   |   |   |-- LowercaseDeclarationStandard.xml
        |       |   |   |   |   |-- Functions
        |       |   |   |   |   |   |-- FunctionDuplicateArgumentStandard.xml
        |       |   |   |   |   |   |-- LowercaseFunctionKeywordsStandard.xml
        |       |   |   |   |   |-- Scope
        |       |   |   |   |   |   |-- StaticThisUsageStandard.xml
        |       |   |   |   |   |-- Strings
        |       |   |   |   |   |   |-- EchoedStringsStandard.xml
        |       |   |   |   |   |-- WhiteSpace
        |       |   |   |   |       |-- CastSpacingStandard.xml
        |       |   |   |   |       |-- FunctionOpeningBraceStandard.xml
        |       |   |   |   |       |-- LanguageConstructSpacingStandard.xml
        |       |   |   |   |       |-- ObjectOperatorSpacingStandard.xml
        |       |   |   |   |       |-- ScopeKeywordSpacingStandard.xml
        |       |   |   |   |       |-- SemicolonSpacingStandard.xml
        |       |   |   |   |-- Sniffs
        |       |   |   |       |-- Arrays
        |       |   |   |       |   |-- ArrayBracketSpacingSniff.php
        |       |   |   |       |   |-- ArrayDeclarationSniff.php
        |       |   |   |       |-- CSS
        |       |   |   |       |   |-- ClassDefinitionClosingBraceSpaceSniff.php
        |       |   |   |       |   |-- ClassDefinitionNameSpacingSniff.php
        |       |   |   |       |   |-- ClassDefinitionOpeningBraceSpaceSniff.php
        |       |   |   |       |   |-- ColonSpacingSniff.php
        |       |   |   |       |   |-- ColourDefinitionSniff.php
        |       |   |   |       |   |-- DisallowMultipleStyleDefinitionsSniff.php
        |       |   |   |       |   |-- DuplicateClassDefinitionSniff.php
        |       |   |   |       |   |-- DuplicateStyleDefinitionSniff.php
        |       |   |   |       |   |-- EmptyClassDefinitionSniff.php
        |       |   |   |       |   |-- EmptyStyleDefinitionSniff.php
        |       |   |   |       |   |-- ForbiddenStylesSniff.php
        |       |   |   |       |   |-- IndentationSniff.php
        |       |   |   |       |   |-- LowercaseStyleDefinitionSniff.php
        |       |   |   |       |   |-- MissingColonSniff.php
        |       |   |   |       |   |-- NamedColoursSniff.php
        |       |   |   |       |   |-- OpacitySniff.php
        |       |   |   |       |   |-- SemicolonSpacingSniff.php
        |       |   |   |       |   |-- ShorthandSizeSniff.php
        |       |   |   |       |-- Classes
        |       |   |   |       |   |-- ClassDeclarationSniff.php
        |       |   |   |       |   |-- ClassFileNameSniff.php
        |       |   |   |       |   |-- DuplicatePropertySniff.php
        |       |   |   |       |   |-- LowercaseClassKeywordsSniff.php
        |       |   |   |       |   |-- SelfMemberReferenceSniff.php
        |       |   |   |       |   |-- ValidClassNameSniff.php
        |       |   |   |       |-- Commenting
        |       |   |   |       |   |-- BlockCommentSniff.php
        |       |   |   |       |   |-- ClassCommentSniff.php
        |       |   |   |       |   |-- ClosingDeclarationCommentSniff.php
        |       |   |   |       |   |-- DocCommentAlignmentSniff.php
        |       |   |   |       |   |-- EmptyCatchCommentSniff.php
        |       |   |   |       |   |-- FileCommentSniff.php
        |       |   |   |       |   |-- FunctionCommentSniff.php
        |       |   |   |       |   |-- FunctionCommentThrowTagSniff.php
        |       |   |   |       |   |-- InlineCommentSniff.php
        |       |   |   |       |   |-- LongConditionClosingCommentSniff.php
        |       |   |   |       |   |-- PostStatementCommentSniff.php
        |       |   |   |       |   |-- VariableCommentSniff.php
        |       |   |   |       |-- ControlStructures
        |       |   |   |       |   |-- ControlSignatureSniff.php
        |       |   |   |       |   |-- ElseIfDeclarationSniff.php
        |       |   |   |       |   |-- ForEachLoopDeclarationSniff.php
        |       |   |   |       |   |-- ForLoopDeclarationSniff.php
        |       |   |   |       |   |-- InlineIfDeclarationSniff.php
        |       |   |   |       |   |-- LowercaseDeclarationSniff.php
        |       |   |   |       |   |-- SwitchDeclarationSniff.php
        |       |   |   |       |-- Debug
        |       |   |   |       |   |-- JSLintSniff.php
        |       |   |   |       |   |-- JavaScriptLintSniff.php
        |       |   |   |       |-- Files
        |       |   |   |       |   |-- FileExtensionSniff.php
        |       |   |   |       |-- Formatting
        |       |   |   |       |   |-- OperatorBracketSniff.php
        |       |   |   |       |-- Functions
        |       |   |   |       |   |-- FunctionDeclarationArgumentSpacingSniff.php
        |       |   |   |       |   |-- FunctionDeclarationSniff.php
        |       |   |   |       |   |-- FunctionDuplicateArgumentSniff.php
        |       |   |   |       |   |-- GlobalFunctionSniff.php
        |       |   |   |       |   |-- LowercaseFunctionKeywordsSniff.php
        |       |   |   |       |   |-- MultiLineFunctionDeclarationSniff.php
        |       |   |   |       |-- NamingConventions
        |       |   |   |       |   |-- ValidFunctionNameSniff.php
        |       |   |   |       |   |-- ValidVariableNameSniff.php
        |       |   |   |       |-- Objects
        |       |   |   |       |   |-- DisallowObjectStringIndexSniff.php
        |       |   |   |       |   |-- ObjectInstantiationSniff.php
        |       |   |   |       |   |-- ObjectMemberCommaSniff.php
        |       |   |   |       |-- Operators
        |       |   |   |       |   |-- ComparisonOperatorUsageSniff.php
        |       |   |   |       |   |-- IncrementDecrementUsageSniff.php
        |       |   |   |       |   |-- ValidLogicalOperatorsSniff.php
        |       |   |   |       |-- PHP
        |       |   |   |       |   |-- CommentedOutCodeSniff.php
        |       |   |   |       |   |-- DisallowBooleanStatementSniff.php
        |       |   |   |       |   |-- DisallowComparisonAssignmentSniff.php
        |       |   |   |       |   |-- DisallowInlineIfSniff.php
        |       |   |   |       |   |-- DisallowMultipleAssignmentsSniff.php
        |       |   |   |       |   |-- DisallowObEndFlushSniff.php
        |       |   |   |       |   |-- DisallowSizeFunctionsInLoopsSniff.php
        |       |   |   |       |   |-- DiscouragedFunctionsSniff.php
        |       |   |   |       |   |-- EmbeddedPhpSniff.php
        |       |   |   |       |   |-- EvalSniff.php
        |       |   |   |       |   |-- ForbiddenFunctionsSniff.php
        |       |   |   |       |   |-- GlobalKeywordSniff.php
        |       |   |   |       |   |-- HeredocSniff.php
        |       |   |   |       |   |-- InnerFunctionsSniff.php
        |       |   |   |       |   |-- LowercasePHPFunctionsSniff.php
        |       |   |   |       |   |-- NonExecutableCodeSniff.php
        |       |   |   |       |-- Scope
        |       |   |   |       |   |-- MemberVarScopeSniff.php
        |       |   |   |       |   |-- MethodScopeSniff.php
        |       |   |   |       |   |-- StaticThisUsageSniff.php
        |       |   |   |       |-- Strings
        |       |   |   |       |   |-- ConcatenationSpacingSniff.php
        |       |   |   |       |   |-- DoubleQuoteUsageSniff.php
        |       |   |   |       |   |-- EchoedStringsSniff.php
        |       |   |   |       |-- WhiteSpace
        |       |   |   |           |-- CastSpacingSniff.php
        |       |   |   |           |-- ControlStructureSpacingSniff.php
        |       |   |   |           |-- FunctionClosingBraceSpaceSniff.php
        |       |   |   |           |-- FunctionOpeningBraceSpaceSniff.php
        |       |   |   |           |-- FunctionSpacingSniff.php
        |       |   |   |           |-- LanguageConstructSpacingSniff.php
        |       |   |   |           |-- LogicalOperatorSpacingSniff.php
        |       |   |   |           |-- MemberVarSpacingSniff.php
        |       |   |   |           |-- ObjectOperatorSpacingSniff.php
        |       |   |   |           |-- OperatorSpacingSniff.php
        |       |   |   |           |-- PropertyLabelSpacingSniff.php
        |       |   |   |           |-- ScopeClosingBraceSniff.php
        |       |   |   |           |-- ScopeKeywordSpacingSniff.php
        |       |   |   |           |-- SemicolonSpacingSniff.php
        |       |   |   |           |-- SuperfluousWhitespaceSniff.php
        |       |   |   |-- Zend
        |       |   |       |-- ruleset.xml
        |       |   |       |-- Docs
        |       |   |       |   |-- Debug
        |       |   |       |   |   |-- CodeAnalyzerStandard.xml
        |       |   |       |   |-- Files
        |       |   |       |   |   |-- ClosingTagStandard.xml
        |       |   |       |   |-- NamingConventions
        |       |   |       |       |-- ValidVariableNameStandard.xml
        |       |   |       |-- Sniffs
        |       |   |           |-- Debug
        |       |   |           |   |-- CodeAnalyzerSniff.php
        |       |   |           |-- Files
        |       |   |           |   |-- ClosingTagSniff.php
        |       |   |           |-- NamingConventions
        |       |   |               |-- ValidVariableNameSniff.php
        |       |   |-- Tokenizers
        |       |       |-- CSS.php
        |       |       |-- Comment.php
        |       |       |-- JS.php
        |       |       |-- PHP.php
        |       |-- scripts
        |           |-- build-phar.php
        |           |-- phpcbf
        |           |-- phpcbf.bat
        |           |-- phpcs
        |           |-- phpcs-svn-pre-commit
        |           |-- phpcs.bat
        |-- symfony
            |-- debug
            |   |-- .gitignore
            |   |-- BufferingLogger.php
            |   |-- CHANGELOG.md
            |   |-- Debug.php
            |   |-- DebugClassLoader.php
            |   |-- ErrorHandler.php
            |   |-- ExceptionHandler.php
            |   |-- LICENSE
            |   |-- README.md
            |   |-- composer.json
            |   |-- phpunit.xml.dist
            |   |-- Exception
            |   |   |-- ClassNotFoundException.php
            |   |   |-- ContextErrorException.php
            |   |   |-- FatalErrorException.php
            |   |   |-- FatalThrowableError.php
            |   |   |-- FlattenException.php
            |   |   |-- OutOfMemoryException.php
            |   |   |-- SilencedErrorContext.php
            |   |   |-- UndefinedFunctionException.php
            |   |   |-- UndefinedMethodException.php
            |   |-- FatalErrorHandler
            |   |   |-- ClassNotFoundFatalErrorHandler.php
            |   |   |-- FatalErrorHandlerInterface.php
            |   |   |-- UndefinedFunctionFatalErrorHandler.php
            |   |   |-- UndefinedMethodFatalErrorHandler.php
            |   |-- Resources
            |   |   |-- ext
            |   |       |-- README.md
            |   |       |-- config.m4
            |   |       |-- config.w32
            |   |       |-- php_symfony_debug.h
            |   |       |-- symfony_debug.c
            |   |       |-- tests
            |   |           |-- 001.phpt
            |   |           |-- 002.phpt
            |   |           |-- 002_1.phpt
            |   |           |-- 003.phpt
            |   |-- Tests
            |       |-- DebugClassLoaderTest.php
            |       |-- ErrorHandlerTest.php
            |       |-- ExceptionHandlerTest.php
            |       |-- HeaderMock.php
            |       |-- MockExceptionHandler.php
            |       |-- Exception
            |       |   |-- FlattenExceptionTest.php
            |       |-- FatalErrorHandler
            |       |   |-- ClassNotFoundFatalErrorHandlerTest.php
            |       |   |-- UndefinedFunctionFatalErrorHandlerTest.php
            |       |   |-- UndefinedMethodFatalErrorHandlerTest.php
            |       |-- Fixtures
            |       |   |-- ClassAlias.php
            |       |   |-- DeprecatedClass.php
            |       |   |-- DeprecatedInterface.php
            |       |   |-- NonDeprecatedInterface.php
            |       |   |-- PEARClass.php
            |       |   |-- ToStringThrower.php
            |       |   |-- casemismatch.php
            |       |   |-- notPsr0Bis.php
            |       |   |-- reallyNotPsr0.php
            |       |   |-- psr4
            |       |       |-- Psr4CaseMismatch.php
            |       |-- Fixtures2
            |           |-- RequiredTwice.php
            |-- finder
                |-- .gitignore
                |-- CHANGELOG.md
                |-- Finder.php
                |-- Glob.php
                |-- LICENSE
                |-- README.md
                |-- SplFileInfo.php
                |-- composer.json
                |-- phpunit.xml.dist
                |-- Comparator
                |   |-- Comparator.php
                |   |-- DateComparator.php
                |   |-- NumberComparator.php
                |-- Exception
                |   |-- AccessDeniedException.php
                |   |-- ExceptionInterface.php
                |-- Iterator
                |   |-- CustomFilterIterator.php
                |   |-- DateRangeFilterIterator.php
                |   |-- DepthRangeFilterIterator.php
                |   |-- ExcludeDirectoryFilterIterator.php
                |   |-- FileTypeFilterIterator.php
                |   |-- FilecontentFilterIterator.php
                |   |-- FilenameFilterIterator.php
                |   |-- FilterIterator.php
                |   |-- MultiplePcreFilterIterator.php
                |   |-- PathFilterIterator.php
                |   |-- RecursiveDirectoryIterator.php
                |   |-- SizeRangeFilterIterator.php
                |   |-- SortableIterator.php
                |-- Tests
                    |-- FinderTest.php
                    |-- GlobTest.php
                    |-- Comparator
                    |   |-- ComparatorTest.php
                    |   |-- DateComparatorTest.php
                    |   |-- NumberComparatorTest.php
                    |-- Fixtures
                    |   |-- dolor.txt
                    |   |-- ipsum.txt
                    |   |-- lorem.txt
                    |   |-- A
                    |   |   |-- a.dat
                    |   |   |-- B
                    |   |       |-- ab.dat
                    |   |       |-- C
                    |   |           |-- abc.dat
                    |   |-- copy
                    |   |   |-- A
                    |   |       |-- a.dat.copy
                    |   |       |-- B
                    |   |           |-- ab.dat.copy
                    |   |           |-- C
                    |   |               |-- abc.dat.copy
                    |   |-- one
                    |   |   |-- a
                    |   |   |-- b
                    |   |       |-- c.neon
                    |   |       |-- d.neon
                    |   |-- r+e.gex[c]a(r)s
                    |   |   |-- dir
                    |   |       |-- bar.dat
                    |   |-- with space
                    |       |-- foo.txt
                    |-- Iterator
                        |-- CustomFilterIteratorTest.php
                        |-- DateRangeFilterIteratorTest.php
                        |-- DepthRangeFilterIteratorTest.php
                        |-- ExcludeDirectoryFilterIteratorTest.php
                        |-- FileTypeFilterIteratorTest.php
                        |-- FilecontentFilterIteratorTest.php
                        |-- FilenameFilterIteratorTest.php
                        |-- FilterIteratorTest.php
                        |-- Iterator.php
                        |-- IteratorTestCase.php
                        |-- MockFileListIterator.php
                        |-- MockSplFileInfo.php
                        |-- MultiplePcreFilterIteratorTest.php
                        |-- PathFilterIteratorTest.php
                        |-- RealIteratorTestCase.php
                        |-- RecursiveDirectoryIteratorTest.php
                        |-- SizeRangeFilterIteratorTest.php
                        |-- SortableIteratorTest.php
