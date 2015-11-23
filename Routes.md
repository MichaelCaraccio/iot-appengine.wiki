Routes
------

### API Url Structure
URL	Method	Parameters	Description

URL                             | Method        |  Parameters       | Description                   |Status
-------------                   | ------------- | -------------     | -------------                 | -------------
/projects                       | POST          |	projects	        | To create new project         | Done
/projects/:page                 | GET		        |                   | Fetching all projects         | Done
/projects/:page/:category       | GET		        | filters           | Fetching projects by category | Done
/project/:id	                  | GET		        |                   | Fetching single project       | Done
/project/:id	                  | PUT		        |                   | Updating single project       | 
/project/:id	                  | DELETE	      |                   | Deleting single project       | Done
/project/join/:id               | POST          |                   | Ask to join a project         | Done
/project/leave/:id              | POST          |                   | leave a project               | Done
/project/accept/:id             | POST          |                   | Accept new user in a project  | Done
/project/refuse/:id             | POST          |                   | Refuse user in a project      | Done
/project/comment/:id            | POST          | comment           | post a comment                | Done
/project/favoris/:id            | POST          |                   | favorise a project            | Done
/project/favoris/:id            | DELETE        |                   | favorise a project            | 
/project/favoris/:id            | GET           |                   | get favoris                   | 
/project/skill/:id              | GET           |                   | get skills of project         | 