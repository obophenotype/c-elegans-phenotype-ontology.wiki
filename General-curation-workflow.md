1. Curate the terms in Google sheets
1. Copy relevant rows/columns to a new spreadsheet if necessary (in particular if you only want to commit a subset of the curated terms into the ontology)
   1. Make sure that column names correspond to the var names in corresponding DOSDP pattern
1. Save spreadsheet as TSV
1. (You could run a [release](https://github.com/obophenotype/c-elegans-phenotype-ontology/wiki/C-elegans-Release-Management) at this point, but be careful not to commit release files and the changed pattern files in the same commit!)
1. Create a new branch, labelled something like abnormalmorphology, or even more specialised
1. Commit the latest changes to pattern or ontology-edit file to new branch. Make to keep any given branch incl commits small, so that they can be reviewed as rapidly as possible (i.e. do not mix a change to a pattern and a new release in the same branch!)
1. Publish branch on GitHub
1. Create pull request
1. Ask for reviews and wait for Travis jobs to complete
1. When happy, merge into master, delete branch
1. Delete branch locally as well to avoid confusion in future
1. Pull latest changes from github into your local repository 