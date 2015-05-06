Welcome to the php-sitemap wiki!

`<?php
header("Content-type: text/xml");

echo '<?xml version="1.0" encoding="UTF-8"?>';
echo '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">';
$id=$_GET['id'];
$i=1;
$kid=$id*20000-19999;
while($i<=20000)
{echo '<url>';
echo '<loc>http://miucv.com/keys/'.$kid.'</loc>';
echo '</url>';
$kid++;
$i++;	
}
echo '</urlset>';
?>`
like this :[http://miucv.com/sitemapindex.xml](http://miucv.com/sitemapindex.xml)