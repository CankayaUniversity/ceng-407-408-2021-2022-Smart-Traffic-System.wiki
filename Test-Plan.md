- [1. Introduction](#1-introduction)
  * [1.1 Version Control](#11-version-control)
  * [1.2 Overview](#12-overview)
  * [1.3 Scope](#13-scope)
  * [1.4 Terminology](#14-terminology)
- [2.    FEATURES TO BE TESTED](#2----features-to-be-tested)
  * [2.1  Login (LG)](#21--login--lg-)
  * [2.2  Register (RG)](#22--register--rg-)
  * [2.3  Accessibility (AC)](#23--accessibility--ac-)
  * [2.4  Hardware Usage (HU)](#24--hardware-usage--hu-)
- [3.    FEATURES NOT TO BE TESTED](#3----features-not-to-be-tested)
- [4.    ITEM PASS/FAIL CRITERIA](#4----item-pass-fail-criteria)
  * [4.1  Exit Criteria:](#41--exit-criteria-)
- [5.    REFERENCES](#5----references)
- [6.    TEST DESIGN SPECIFICATIONS](#6----test-design-specifications)
  * [6.1  Login (LG)](#61--login--lg-)
    + [6.1.1 Sub features to be tested](#611-sub-features-to-be-tested)
      - [6.1.1.1    Admin (LG.AD)](#6111----admin--lgad-)
      - [6.1.1.2    User (LG.US)](#6112----user--lgus-)
    + [6.1.2 Test Cases](#612-test-cases)
  * [6.2  Register (RG)](#62--register--rg-)
    + [6.2.1 Sub features to be tested](#621-sub-features-to-be-tested)
      - [6.2.1.1    Admin (RG.AD)](#6211----admin--rgad-)
      - [6.2.1.2    User (RG.US)](#6212----user--rgus-)
    + [6.2.2 Test Cases](#622-test-cases)
  * [6.3  Accessibility (AC)](#63--accessibility--ac-)
    + [6.3.1 Subfeatures to be tested](#631-subfeatures-to-be-tested)
      - [6.3.1.1    System (Sys.AD)](#6311----system--sysad-)
    + [6.3.2 Test Cases](#632-test-cases)
  * [6.4  Hardware Usage (HU)](#64--hardware-usage--hu-)
    + [6.4.1 Subfeatures to be tested](#641-subfeatures-to-be-tested)
      - [6.4.1.1    System(Sys.AD)](#6411----system-sysad-)
    + [6.4.2 Test Cases](#642-test-cases)
- [7. Detailed Test Cases](#7-detailed-test-cases)
  * [7.1  LG.AD.US 01](#71--lgadus-01)
  * [7.2 LG.AD.US 02](#72-lgadus-02)
  * [7.3  LG.AD.US 03](#73--lgadus-03)
  * [7.4  LG.AD.US 04](#74--lgadus-04)
  * [7.5  RG.AD.US 01](#75--rgadus-01)
  * [7.6  RG.AD.US 02](#76--rgadus-02)
  * [7.7  RG.AD.US 03](#77--rgadus-03)
  * [7.8  RG.AD.US 04](#78--rgadus-04)
  * [7.9  AC.SYS 01](#79--acsys-01)
  * [7.10 AC.SYS 02](#710-acsys-02)
  * [7.11 AC.SYS 03](#711-acsys-03)
  * [7.12 AC.SYS 04](#712-acsys-04)
  * [7.13 AC.SYS 05](#713-acsys-05)
  * [7.14 AC.SYS 06](#714-acsys-06)

# 1. Introduction
## 1.1 Version Control

![image](https://user-images.githubusercontent.com/82037692/172231718-1ed4bea3-b1d8-4cce-b38f-68d4f9eea936.png)

## 1.2 Overview
Interface accessibility, hardware usage, database connection will be tested 

## 1.3 Scope
This document will include the scenarios about every possible bug that can occur and their testing phases.

## 1.4 Terminology

![image](https://user-images.githubusercontent.com/82037692/172231857-bbcdc828-3fb3-487d-bc60-53df478c70b9.png)

# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
## 2.1 	Login (LG)
All the users must login successfully to the system.

## 2.2 	Register (RG)

All the users must register successfully to the system.
 
   

## 2.3 	Accessibility (AC)

   Home page, regions page, contact page, login page, register page, must be successfully accessible.

## 2.4 	Hardware Usage (HU)

   Hardware usage must be optimal.
 

# 3.	FEATURES NOT TO BE TESTED
Real time process because we don’t have the necessary equipment.
# 4.	ITEM PASS/FAIL CRITERIA
Login and register pass if the user logins or registers successfully.
Accessibility passes if the pages are successfully accessed.
Hardware usage passes if the hardware usage is optimal.
## 4.1 	Exit Criteria:
•	100% of the test cases are executed
•	100% of the test cases passed
•	All test cases passed

# 5.	REFERENCES

* [1] Group2_SRS_100, January 16, 2022
* [2] Group2_SDD_100, January 16,2022 

# 6.	TEST DESIGN SPECIFICATIONS
## 6.1 	Login (LG)

### 6.1.1 Sub features to be tested
#### 6.1.1.1	Admin (LG.AD)
The admin can successfully login.
#### 6.1.1.2	User (LG.US)
The user can successfully login.

### 6.1.2 Test Cases
Here list all the related test cases for this feature

![image](https://user-images.githubusercontent.com/82037692/172232218-052428a7-fc56-4086-8199-cd3eb7e52417.png)

## 6.2 	Register (RG)

### 6.2.1 Sub features to be tested
#### 6.2.1.1	Admin (RG.AD)
Admin can be registered successfully
#### 6.2.1.2	User (RG.US)
User can be registered successfully

### 6.2.2 Test Cases
Here list all the related test cases for this feature

![image](https://user-images.githubusercontent.com/82037692/172232335-0b53373b-9959-440a-8973-bb68d48fc32f.png)

## 6.3 	Accessibility (AC)
### 6.3.1 Subfeatures to be tested
#### 6.3.1.1	System (Sys.AD)
* Ram mustn’t be used more than 60%
* CPU mustn’t be used more than 60%
* GPU mustn’t be used more than 40%
### 6.3.2 Test Cases
Here list all the related test cases for this feature

* Home page, regions page, contact page, login page, register page

![image](https://user-images.githubusercontent.com/82037692/172232505-51e605d2-fcc8-42ae-a413-75027988e7aa.png)

## 6.4 	Hardware Usage (HU)
### 6.4.1 Subfeatures to be tested
#### 6.4.1.1	System(Sys.AD)
* Ram mustn’t be used more than 60%
* CPU mustn’t be used more than 60%
* GPU mustn’t be used more than 40%

![image](https://user-images.githubusercontent.com/82037692/172232593-67a04333-2448-4a01-a0a9-80e189cff23c.png)


### 6.4.2 Test Cases
Here list all the related test cases for this feature

# 7. Detailed Test Cases

## 7.1 	LG.AD.US 01

![image](https://user-images.githubusercontent.com/82037692/172234503-670fac08-93dc-4ed4-b295-5dc4fda7c7ea.png)

## 7.2 LG.AD.US 02
![image](https://user-images.githubusercontent.com/82037692/172234919-be4193dc-51c2-410b-accb-d01c18b4585c.png)

## 7.3 	LG.AD.US 03
![image](https://user-images.githubusercontent.com/82037692/172234958-82101ef9-2c9b-44e3-bebb-56555938f91e.png)

## 7.4 	LG.AD.US 04
![image](https://user-images.githubusercontent.com/82037692/172234988-ec847138-36b6-418f-8116-05d71e574e60.png)

## 7.5 	RG.AD.US 01
![image](https://user-images.githubusercontent.com/82037692/172235032-bc304daa-ceda-4e06-8e9f-0a9a20db606a.png)

## 7.6 	RG.AD.US 02
![image](https://user-images.githubusercontent.com/82037692/172235074-ca583297-5b3c-4c18-a1b6-92e773f882c8.png)

## 7.7 	RG.AD.US 03
![image](https://user-images.githubusercontent.com/82037692/172235110-55bd5fae-8561-4cce-ac50-d7e950c74d51.png)

## 7.8 	RG.AD.US 04
![image](https://user-images.githubusercontent.com/82037692/172235153-573fdffb-0ee5-4ed5-97fa-ac12c9676137.png)

## 7.9 	AC.SYS 01
![image](https://user-images.githubusercontent.com/82037692/172235182-c5b32d8c-c025-4f77-9dea-0568c92d804f.png)

## 7.10 AC.SYS 02
![image](https://user-images.githubusercontent.com/82037692/172235292-79cd899d-97a7-44f0-9f1e-65febae2640e.png)

## 7.11 AC.SYS 03
![image](https://user-images.githubusercontent.com/82037692/172235317-fd2cd913-9478-422e-a681-da7dfcd63d3b.png)

## 7.12 AC.SYS 04
![image](https://user-images.githubusercontent.com/82037692/172235434-aabab23a-e0eb-4e84-b25e-9b1bd0953918.png)

## 7.13 AC.SYS 05
![image](https://user-images.githubusercontent.com/82037692/172235453-a8ccbc9b-413e-426c-a2e2-2ef31daf1df2.png)

## 7.14 AC.SYS 06
![image](https://user-images.githubusercontent.com/82037692/172235477-220f35b8-e995-4148-843b-8ce7c2ade85a.png)

