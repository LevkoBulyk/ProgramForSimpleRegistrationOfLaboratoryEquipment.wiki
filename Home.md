### Why I choose this theme?
There is a very real problem experienced by myself. There are a lot of laboratory equpment (e.g. chemical ware) in the lab, where I am proceeding experiments for my master thesis. It is all over the every where. But when you need something particular, it is very difficult, and even impossible to find it. So I found simple program for reckoning of the availability and location of some kind of laboratory equipment very helpfull.

### Business requirements.``
1. Show list of all laboratory equpment
2. Show list of all persons, who did not return what they had taken
3. Create record of of act of taking/returning of the piece of equipment

### Application Features
1. Show list of all available equipment
2. Make a record about the act of taking of the piece of equipment
3. Make a record about the act of returning of the piece of equipment
4. Show list of all person, who took and did not return yet

### Instructions for developers
If you want improve this programm, this instruction is very for you. It helps you to expand all that you need. Please adhere strictly to this "expanding plan".


1. Clon my repository to you computer:

   a. Create somwhere new folder, in which project will lay;

   b. Run Git Bush on this folder;

   c. Clone my repository: type 'git clone It's link: ttps://github.com/LevkoBulyk/ProgramForSimpleRegistrationOfLaboratoryEquipment.git' in command line;

   d. There are another ways to clon repository.


2. Now you need to raise up database with witch program will work:

   a. Open folder with project and find there folder with name "SQL_Database": .../ProgramForSimpleRegistrationOfLaboratoryEquipment/LabEquipment.Database/SQL_Database/

   b. There are five files. Open file CREATE.sql;

   c. Copy Server name of your local server and connect to it;

   d. When you are conected, you may press F5 to execute code;

   e. Then open files from that same folder named INSERT.sql, PROCS.sql and execute them. Database is raised up.


3. Last step:

   a. Open file LabEquipment.sln in base folder and set the project with name LabEquipment.DesctopUI as a StartUp project;

   b. Open in Visual Studio file App.config. On line 8 paste Server name, that you copied on step 2c after 'Server=____;Database=LabEquipment;...';

   c. Press F5 and program must work properly.


### Class Diagram