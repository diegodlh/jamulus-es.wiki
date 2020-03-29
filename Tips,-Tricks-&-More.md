[Home](Home) \> Tips, Tricks & More



## Making a server status page

With the `-m` and `-a` command line arguments a server statistic information can be generated to be put on a web page. 

Here is an example php script using the server status file to display the current server status on a html page (assuming the following command line arguments to be used: `-m /var/www/stat1.dat -a jamulus.dyndns.org`):

~~~
<?php
function loadserverstat ( $statfilename )
{
   $datei = fopen ( $statfilename, "r" );
   while ( !feof ( $datei ) )
   {
	  $buffer = fgets ( $datei, 4096 );
	  echo $buffer;
   }
   fclose($datei);
}
?>
<?php loadserverstat ( "stat1.dat" ); ?>
~~~