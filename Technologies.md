> Web server
### I place the content on a web server hosted locally
So the technology used for the local web server is strictly PHP.
To actually put the server on you simply go to the cli (in windows it's just the CMD)
then pass the following snippet: 
```
php -S localhost:8000
```
optionally you are also allowed to add a custom document root, for instance if you want to start the server from a different 
path, just pass in ```-t``` switch to the above command and add your path.

I use version 7.4 and it works very quiet and comfy from home.
It can also work on the web if required, but does not give the same flex as a cpanel hosting provider.
Most of the arguments are passed through the PHP CLI!
Read more at [PHP.NET](https://php.net)
> Domain Hosting
### I also have a online server and domain to enable access for online users
> File Transfers
### Finally, some of the data is pushed to the net using basic ftp
> Frameworks
### I add a couple of frameworks to help me add design features and PHP codes.
[LEECH](https://gatsfield.com)
## Here's an snippet of how to iterate through a folder system and display the results nicely
```
class Recursive_Reflection_Iterator{
 public function Recursive_Iterator(){
  define('__PATH__', 'core');
  $Iterator = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(__PATH__);
foreach($Iterator as $_){
 printf("Path/File <br/>%s<br/>", $_);
}
}
 public function Recursive_Method(){
  $Reflection = new ReflectionClass(__CLASS__);
  $Reflection = $Reflection->getMethod(__METHOD__);
  $Reflections = $Reflection->getMethods(ReflectionProperty::IS_PUBLIC);
  printf("%s", $Reflection);
 foreach($Reflections as $__){
  printf("%s", $__);
 }
}
}
```