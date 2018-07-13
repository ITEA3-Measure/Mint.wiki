![MINT DB](https://github.com/ersilva/Mint/blob/master/public/images/mint_db.png)
### efsms
Stores information for every machine implemented in Mint with the corresponding information : machine name, description, category, roles, recommendation message, threshold, and file name where the machine is implemented.
### measures
Every register is a measure related to a efsm. A machine can use one or more measures.
### projects
Stores information about the projects to which the mint tool was integrated, storing an internal id for Mint and the id assigned to the project on the platform.
### analyses
Represents an instance of an efsm in a project. It's related to a particular project and efsm, with custom name, description, threshold and recommendation message. Also have a status that indicates if it's active or inactive.
### instances
An instance represent a measure instance inside the project. It stores the name of the instance for the related measure and analysis.
### recommendations
Stores information of every recommendation made by a efsm in a project. Every recommendation is related to an analysis (instance of a efsm in a project) with a custom message, description (input values and threshold) and status.