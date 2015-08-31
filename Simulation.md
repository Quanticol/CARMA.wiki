1 - In order to perform a manual simulation, we need to run the generated files from the model as a Java application. Expand the Project folder.

![ms01](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_01.png)

2 - Expand the src-gen folder.

![ms02](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_02.png)

3 - Under carma.[modelname] you should find a series of files. There will be a file named after one of the declared systems in the .carma model created. In the template Model.carma there is a system block called "Simple" `system Simple{}`, therefore we see a generated system file here called "Simple.java". There is one system file per declared system block.

![ms03](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_03.png)

5 - Right click the system .java file, and select "Run as >> Java Application"


![ms04](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_04.png)

![ms05](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_05.png)

6 - The simulator should then simulate the system, and printout the measures to the console view

![ms06](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_06.png)

7 - The measures block is declared in the carma model

![ms07](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_07.png)

8 - Put the console output to full screen

![ms08](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_08.png)

9 - For each measure, we see the name of the measure, the arguments that measure was declared with and then then the output results:

![ms09](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_09.png)

![ms10](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_10.png)

![ms11](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/manualsim/ms_11.png)
