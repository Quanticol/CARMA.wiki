1 - In order to perform a manual simulation, we need to run the generated files from the model as a Java application. Expand the Project folder.

![ms01](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_1.png)

2 - Expand the src-gen folder.

![ms02](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_2.png)

3 - Under carma.[modelname] you should find a series of files. There will be a file named after one of the declared systems in the .carma model created. In the template Model.carma there is a system block called "Simple" `system Simple{}`, therefore we see a generated system file here called "Simple.java". There is one system file per declared system block.

![ms03](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_3.png)

5 - Right click the system .java file, and select "Run as >> Java Application"


![ms04](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_4.png)

![ms05](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_5.png)

6 - The simulator should then simulate the system, and printout the measures to the console view

![ms06](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_6.png)

7 - The measures block is declared in the carma model

![ms07](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_7.png)

8 - Put the console output to full screen

![ms08](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_08.png)

9 - For each measure, we see the name of the measure, the arguments that measure was declared with and then then the output results:

![ms09](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_09.png)

![ms10](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_10.png)

![ms11](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_11.png)

![ms11](https://raw.githubusercontent.com/Quanticol/CARMA/master/RESOURCES/simulate/sim_12.png)
