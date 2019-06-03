## Working in progress

## 1. Preamble

This toolbox was developed at the Computer Vision Laboratory (_Laboratório de Visão Computacional_ - [LAVI](http://iris.sel.eesc.usp.br/lavi/)), at the University of São Paulo, São Carlos. The proposed toolbox was developed on [MATLAB](www.mathworks.com) and is intended for academic usage, please review the [license file](https://github.com/LAVI-USP/DBT-Reconstruction/blob/master/LICENSE). This is the first version of this manual, so if you have any concern, suggestion, bug report, please send me an email.

## 2. Introduction

This software was firstly presented at this [paper](https://doi.org/10.1007/978-981-13-2517-5_53), and further validated at this [paper](https://doi.org/10.1117/12.2512977). If you use the toolbox, our group will be very grateful if you refer to any of these papers.  

The toolbox was developed based on the cone-beam computed tomography (CBCT) [code](http://www.mathworks.com/matlabcentral/fileexchange/35548-3d-cone-beam-ct–cbct–projection-backprojection-fdk-iterative-reconstructionmatlab-examples), and further extended to the digital breast tomosynthesis (DBT) geometry, as illustrated in this Figure: 

![Imgur](https://i.imgur.com/v5VBmR2.png)

Two commercial DBT systems were used as a reference for the geometry. The first one from General Electric [(GE)](www.gehealthcare.com), model Senographe Essential, and the second from [Hologic](www.hologic.com), model Selenia Dimensions. It is important to note that there is an angle movement on the latter system, while the former is stationary. Section X has some specific information for the implementation of detector rotation geometry.

Each code on this software has its own comments, input requirements and output variables. Also, each method has specific references. Make sure to read them as you go deep in the codes.

## 3. Configuration

The main code is named `Reconstruction.m`, and each specific reconstruction method has its proper name, e.g., `SART.m`. All other functions are located at the `Functions` folder, and the geometry configuration files are located at the `Parameters` folder. Follow these specific steps in order to perform a simple reconstruction.