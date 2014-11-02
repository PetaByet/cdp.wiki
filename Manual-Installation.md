In case the automatic installer does not support your OS/Package Manager or you do not want to use Apache, you may install CDP.me manually. Here is how:

<ol>
<li>Install the following software packages:
<ol>
<li>A web server (eg. Apache, Nginx, Lighttpd, LightSpeed)</li>
<li>PHP<ol><li>PHP Core</li><li>PHP CLI</li><li>PHP Mcrypt (optional, but recommended)</li></oli></li>
<li>Sendmail (for PHP mail();)</li>
<li>git</li>
<li>cron</li>
</ol>
<li>Download CDP.me <code>git clone https://github.com/PetaByet/cdp.git</code></li>
<li>Move CDP.me to your web server's document root</li>
<li>Update config.php with the document root, and any other changes that you would like to make</li>
<li>Create a directory to store backups <code>mkdir files && chmod -R 777 files</code></li>
<li>Set database permissions <code>chmod -R 777 includes/*.json</code></li>
<li>Restrict file access<ul><li>For Apache: <code>mv htaccess.txt .htaccess</code></li><li>For other web servers: Make sure you block .json and .tar.gz files from the public.</li></ul>IP restrictions are also highly recommended.</li>
</ol>