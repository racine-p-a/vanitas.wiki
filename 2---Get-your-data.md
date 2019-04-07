## Get your data

All your data will be recorded in a .csv file located `/file/location/of/your/application/vanitas/src/data/VanitasVisitors.csv.`

```PHP
/* 
 * Naive, simple and inefficient way to get your data.
 * See below to get an efficient way.
 */
$fp = fopen('/location/of/your/VanitasVisitors.csv', 'r');
while ( ($data = fgetcsv($handle) ) !== FALSE ) {
    var_dump($data);
}
```
Imagine two peoples saw your main page, you will get a result like this :

```PHP
array(20) {    // Your first visitor
  [0]=>
  string(10) "2019-04-07"                  // The date when they come to this page.
  [1]=>
  string(8) "19:20:09"                     // The hour when they come to this page.
  [2]=>
  string(9) "127.0.0.1"                    // Their IP.
  [3]=>
  string(1) "1"                            // IPV4 ?
  [4]=>
  string(1) "0"                            // ipv6 ?
  [5]=>
  string(28) "http://localhost/mywebsite/" // The page visited.
  [6]=>
  string(0) "http://www.google.com/"       // Coming from this page
  [7]=>
  string(8) "France"                       // Country of this visitor
  [8]=>
  string(2) "FR"                           // Tag in 2 letters of the country
  [9]=>                                    //  of this visitor (often useful)
  string(3) "FRA"                          // Tag in 3 letters of the country
  [10]=>                                   // of this visitor (often useful)
  string(76) "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:66.0) Gecko/20100101 
Firefox/66.0"                             // Raw user agent received
  [11]=>
  string(1) "0"                            // Is it a bot ?
  [12]=>
  string(7) "Firefox"                      // Which browser did your visitor used to ?
  [13]=>
  string(4) "66.0"                         // Which browser version ?
  [14]=>
  string(5) "Gecko"                        // Which webengine ?
  [15]=>
  string(1) "1"                            // On a device with 64 bits processor ?
  [16]=>
  string(1) "0"                            // On a mobile device ?
  [17]=>
  string(5) "Linux"                        // Which OS family (linux/windows/mac) ?
  [18]=>
  string(7) "unknown"                      // Which version of this OS ?
  [19]=>
  string(7) "unknown"                      // Which name of this OS ?
}
array(20) {     // Your second visitor
  [0]=>
  string(10) "2019-04-07"
  [1]=>
  string(8) "19:20:38"
  [2]=>
  string(9) "127.0.0.1"
  [3]=>
  string(1) "1"
  [4]=>
  string(1) "0"
  [5]=>
  string(28) "http://localhost/p-a-racine/"
  [6]=>
  string(0) ""
  [7]=>
  string(8) "Reserved"
  [8]=>
  string(2) "ZZ"
  [9]=>
  string(3) "ZZZ"
  [10]=>
  string(76) "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:66.0)
 Gecko/20100101 Firefox/66.0"
  [11]=>
  string(1) "0"
  [12]=>
  string(7) "Firefox"
  [13]=>
  string(4) "66.0"
  [14]=>
  string(5) "Gecko"
  [15]=>
  string(1) "1"
  [16]=>
  string(1) "0"
  [17]=>
  string(5) "Linux"
  [18]=>
  string(7) "unknown"
  [19]=>
  string(7) "unknown"
}
```

### Efficient way

If you have thousands and thousands of records, your tries to read your data might be quite long and could overload your server. So, I prepared for you something that I hope will be efficient. :D

```PHP
// Import a class that will iterate on your file.
require_once 'path/to/your/vanitas/folder/vanitas/src/BigFileIterator.php';
$largefile = new BigFileIterator(
    'path/to/your/folder/vanitas/src/data/geo-ip/IpToCountry.csv'
);
$iterator = $largefile->iterate("Text");
// You can now browse all your recorded data.
foreach ($iterator as $line) {
    // Do whatever stuff you want for each line.
    var_dump($line); // Example : display each line.
}
```
