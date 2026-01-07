# Delete-php-xml
&lt;?php $index=$_POST['index'];  $xml= new DOMDocument(); $xml->load ('trainee.xml');  $trainers= $xml->getElementsByTagName('trainee'); $trainers->item($index)->parentNode-> removechild ($trainers->item ($index));  $xml-> save ('trainee.xml'); ?>
