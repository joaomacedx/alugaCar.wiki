# **New Branch in git**

- The main branch is the production branch.
- The develop branch is the development branch.

The other branches are where developers are working to update or implement features or fix bugs.

## **Standard naming for branch creation**

`<prefix>/<activity>/<id issue or PR>_description`

- **prefix**
     - analysis - when you are performing some analysis, or report
     - feature - when a new feature will be implemented
     - bug - when fixing a bug in the production environment
     - doc - when related to writing or updating a Documentation
     - release - when it is a branch to upload to the homologation branch
- **id issue or PR**:
     - issue id, referring to the implementation
     - Id of the PR, referring to the implementation


**Examples**:

- feature/71_repository-to-return-list-of-employees
- bug/72_login_page_correction_in_sigin
- analysis/73_generate_csv_about_first_period_profit
-doc/74_swagger_documentacion_of_method_get_employe