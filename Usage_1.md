## Usage
The script is designed to run on the command line using one parameter, --config, used to identify the project and applications to include in the presentation.

    ARG <config.json>

# Configuration file
The Assessment Deck Generation Tool is configured using a json formatted file.  The file is divided into three sections, general configuration, application list and rest configuration.  
#### General Configuration
The general configuration section contains four parts,  
* company - the name of the company as it will appear on the report
* project name - the name of the project as it will appear on the report
* template - the absolute location of the report template
* output - the absolute location of the report output folder

#### Application list
This section contains a list of all applications that will be used in the report.  It is divided into three parts,  
* aip - the application schema triplet base
* highlight - the name of the application as it appears in the Highlight portal
* title - the name of the application to be used in the report

aip is the only required in this section.  If Highlight or title are empty or left out the aip value will be used.

#### REST Configuration
The REST configuration is divided into two parts, AIP and Highlight.  Both configurations contain 
* Active - toggle to turn REST service on/off
* URL - the service base URL 
* user - login user id
* password - login password (non-encrypted)

The Highlight configuration contains an additional field, instance, which refers to the login instance id.

#### Sample configuration

    {
        "company":"MMA Company Name",
        "project":"Project Name",
        "template":"C:/com.castsoftware.uc.arg/Template.pptx",
        "output":"C:/output/folder",
        "application":[
            {
                "aip":"triplet_base_name",
                "highlight":"highlight_name",
                "title":"application title"
            },
            {
                "aip":"triplet_base_name",
                "highlight":"highlight_name",
                "title":"application title"
            }, ...
        ],
        "rest":{
            "AIP":{
                "Active":true,
                "URL":"http://<URL>:<Port>/rest/",
                "user":"user_name",
                "password":"user_pasword"
            },
            "Highlight":{
                "Active":true,
                "URL":"https://<URL>/WS2/",
                "user":"user_name",
                "password":"user_pasword",
                "instance":"instance id"
            }
        }
    }

