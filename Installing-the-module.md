To install the module manualy:</p>

-Download the latest [release](https://github.com/Pyth3rEx/esx_dmvschool/releases)</p>
***

-Unzip /esx_dmvschool in /[ESX] as shown below: (*are non-necessary files/folder)</p>
```
-server-data
 -resources
  -[ESX]
   -esx-dmvschool
    -client
    -html
    -locales
    -localization
    -server
    *LICENSE
    *README.md
    -_ressource.lua
    -config.lua
    *esx_dvmschool.sql
```
***

-Import /esx_dmvschool.sql to your database, make sure to change "DATABASENAME" to your database's name. Should be "EssentialMode" in most cases.</p>
***

-Add the below in your server.cfg, if you are confused just add it below the others "start esx-nameOfRessource" </p>
```start esx_dmvschool```
***
