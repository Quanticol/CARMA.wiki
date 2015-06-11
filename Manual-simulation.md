1 - In order to perform a manual simulation, we need to run the generated files from the model as a Java application

![ms01](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_01.png)

2 - Expand the Project folder

![ms02](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_02.png)

3 - Expand the src-gen folder

![ms03](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_03.png)

4 - Under carma.[modelname] you should find a series of files. There will be a file named after one of the declared systems in the .carma model created. In the template Model.carma there is a system block called "Simple" `system Simple{}`, therefore we see a generated system file here called "Simple.java". There is one system file per declared system block.

![ms04](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_04.png)

5 - Right click the system .java file, and select "Run as >> Java Application"

![ms05](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_05.png)
![ms06](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_06.png)

6 - The simulator should then simulate the system, and printout the measures to the console view

![ms07](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_07.png)

7 - The measures block is declared in the carma model

![ms08](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_08.png)

8 - Put the console output to full screen

![ms09](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_09.png)
![ms10](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_10.png)
![ms11](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_11.png)
