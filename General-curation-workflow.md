1. Curate the terms in Google sheets
1. Copy relevant rows/columns to a new spreadsheet if necessary (in particular if you only want to commit a subset of the curated terms into the ontology)
   1. Make sure that column names correspond to the var names in corresponding DOSDP pattern
1. Save spreadsheet as TSV
1. (Run [release](https://github.com/obophenotype/c-elegans-phenotype-ontology/wiki/C-elegans-Release-Management))
1. Create a new branch, labelled something like abnormalmorphology, or even more specialised
1. Publish branch on GitHub
1. Ask for reviews and wait for Travis jobs to complete
1. When happy, merge into master, delete branch
1. Delete branch locally as well to avoid confusion in future
1. Pull latest changes from github into your local repository 