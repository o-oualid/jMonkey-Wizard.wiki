Welcome to the jMonkey-Wizard wiki!
# How to create a template?

jMonkey Wizard has some special words that you need to know if you want to create a template.
those are all the special words, for now, their values are taken from user input in the UI. 
1. package 
2. gameName
3. javaVersion
4. gradleVersion
5. jmeV 

to use them first start the file where you want to use this words with $ for example "$file" this will tell the wizard that this file contains special keywords, next put the keyword that you want her value in "${}"for example to get the jme version use this "${jmeV}".

if you want to create directories using the package just create a directory in your template and name it "$package".
this will replace this dir with package directories for example if the package is com.jme.game then 3 dirs will be created in the place of the $package and all the files in the $package sir will be copied to the package dir. 