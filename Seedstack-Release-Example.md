Document below describes the steps taken release version 19.11 of Seedstack.
(Knowing that no component had been released since version 19.7.) 

##  Github

###  Overview

Github lists repositories order by latests modification date, decreasing. 
Like in bintray, this enables to identify all components modified since latest change to "distribution" project.

###  Release 19.11

#### kafka-addon
Changlog indicates no update since 2.0.0.
Commit list shows only tests have been added since 2.0.0.

=> Nothing to do

#### poms
Changes:
Update of checkstyle plugin dependency.

Github:
- Update changelog version date.
- Copy changes.
- Releases -> Draft a new release
- Paste version v3.4.8 (start with a "v") as tag, and comment
- Paste changes in Comment, with starts to get the bullet list, and adding bold (two stars) on change type. 
(See capture)

This triggers a build in Travis CI, and pushes the artifacts to bintray

bintray:
jars (Maven) -> publish all

#### seed
Update change log date
Change pom.xml parent (v3.4.8)
Commit -> Push (nheverest)
Pull Request between nheverest and seedstack
Validation by Adrien

This triggers a build in Travis CI

Release :
v3.9.1
- Copy changes.
- Releases -> Draft a new release
- Paste version v3.4.8 (start with a "v") as tag, and comment
- Paste changes in Comment, with starts to get the bullet list, and adding bold (two stars) on change type. 

![Draft a new release](https://github.com/Nheverest/hstseed/blob/master/Draft_a_new_release.jpg)

This triggers a build in Travis CI.

bintray
==> bintray (276 unpublished files = ok)
jars -> "Publish all"

#### business
v4.3.0
- Copy changes.
- Releases -> Draft a new release
- Paste version v4.3.0 (start with a "v") as tag, and comment
- Paste changes in Comment, with starts to get the bullet list, and adding bold (two stars) on change type. 

This triggers a build in Travis CI.

bintray
==> bintray (52 unpublished files = ok)
jars -> "Publish all"

#### jpa-addon (depends on business)
Use seedstack 3.9.1

#### scheduling-addon
Use seedstack 3.9.1

#### jms-addon
Use seedstack 3.9.1
#### oauth-addon
Use seedstack 3.9.1

#### feign-addon
Use seedstack 3.9.1

#### distribution
Use seedstack 3.9.1
Name proposal: Tulip

