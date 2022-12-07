Welcome to the DataChallengeWork-loginator wiki!

## changes relative to Jake's code

* add in Loginator - can find files that are not used

* add a dump routine that prints out the project info - may duplicate API dump

* add some utilities to deal with None->string and make did's from namespace/name -> metacatutils package? 

* move the lar command into a wrapper that should be able to handle dd, samweb and was

* Wrapper and loginator  need full on files sent to Lar. input_replicas so you can use that info. 

* use loginator code to make files as failed if not used

* make the MarkFiles method capable of marking the unused files as "failed"

* add in application information. (Doesn't work yet)

## questions:

* why is file namespace useful as an argument in the query?  I think this should be output namespace

* should we mark legitimately unused files as failed or should there be another option.  

* should project file entries have the worker id attached? 

* should projects have a “name” so one can make log files appropriately?

* for now should we make fcl file name the appname - and get that into output metadata.

