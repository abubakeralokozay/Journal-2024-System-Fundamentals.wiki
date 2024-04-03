Lab Journal -Scripting #1

Powershell uses “Cmdlets” which are named according to a verb-noun naming standard. This pattern can help you to understand what they do and to search for them. It also helps cmdlet developers create consistent names.
Get-Command: The Get-Command cmdlet “gets” all of “commands”s  available on your system. 

 When you create a power shell script the extension is always .txt and file format is .txt as well.
Makes it easier to manage.
 The commands that we used was 
Get-Command File
“Test- Path” and follow up with the path with space
Get - Filehash followed by the path of the file you wish to get the hash of.
$SiteAdress = "http://google.com"
$HttpContent = Invoke-WebRequest -URI $SiteAdress
$HttpContent.Links | Foreach {$_.href }

Above are the lines to scrape a website in notepad. And save the file as scrape.ps1

Now add modify the script with the highlighted changes and save it:

param([string]$a
$SiteAdress = $a
the rest is same as above.


These changes have made your script into an easily reusable web site scraping tool by adding a variable.

In Powershell we can now do the following with our script:

C:\Users\eshore\Desktop\scrape “gnu.org”


