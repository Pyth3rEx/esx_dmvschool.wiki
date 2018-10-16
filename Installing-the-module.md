To install the module manualy:

-Download the latest [release](https://github.com/Pyth3rEx/esx_dmvschool/releases)
-Unzip /esx_dmvschool in /[ESX] as shown below: (*are non-necessary files/folder)
`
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
`
-Import /esx_dmvschool.sql to your database, make sure to change "DATABASENAME" to your database's name. Should be "EssentialMode" in most cases.
-Add the below in your server.cfg, if you are confused just add it below the others `start esx-nameOfRessource`
`start esx_dmvschool`