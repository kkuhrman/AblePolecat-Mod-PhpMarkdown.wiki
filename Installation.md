1. Get Michael Fortin's [PHP Markdown](https://github.com/michelf/php-markdown) class library.
2. Best practice is to install class libraries in the ./usr/libs folder of your Able Polecat project. The easiest way to maintain your project is by cloning the above project in your ./usr/libs folder.
3. Clone this project in your ./usr/mods folder
4. Add the following to ./etc/polecat/conf/libs.xml:
<
     <classLibrary id="php-markdown" name="php-markdown" type="LIB" use="1">
       <fullPath>C:\wamp\www\polecat\private\usr\libs\php-markdown\Michelf</fullPath>
     </classLibrary>
>
5. Register the component:
