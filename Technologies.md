> Web server
### I place the content on a web server hosted locally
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