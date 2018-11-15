1. In your terminal, go to src/ontology
1. execute `./run.sh make prepare_release`, which will run the entire release pipeline (updateding imports, compiling patterns, exporting release artefacts such as base, merged).
1. Make sure pattern defined phenotypes are excluded from the no-edit EQ import 
   1. Run: ./run.sh robot query -f csv -i wbphenotype-merged.owl --query ../sparql/terms-more-than-one-def.sparql terms-more-than-one-def.txt
   1. This creates a file src/ontology/terms-more-than-one-def.txt which contains all the classes with duplicate logical definitions. 
   1. Remember, there can be multiple definitions for two reasons:
      1. You created an new EQ in a tsv and did not delete it from the wbphenotype_eq_noedit.owl file (likely reason)
      1. An EQ for the same IRI is defined in multiple patterns (say WBP_001 is in abnormal.tsv and abnormalMorphology.tsv) <- that would be a bug and needs to be remedied.
