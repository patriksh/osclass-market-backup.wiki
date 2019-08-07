### Installation process
1. Download your location file from [here](https://github.com/webmods-croatia/love-osclass/tree/master/locations).
2. Import the location file.
   * Method 2 A:
   Import it to via OSClass' import system -Admin panel > Tools > Import
   * Method 2 B:
   Change /*TABLE_PREFIX*/ for whatever your prefix is.
   Import it via phpMyAdmin or similar tools.

### Notes
Installing new locations could be a very long process due to the big amount of data being transferred. You could raise your max_execution_limit on the PHP.ini file or install new locations manually.