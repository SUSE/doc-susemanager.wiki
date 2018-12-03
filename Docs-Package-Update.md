##SUSE Manager Documentation Package Update (susemanager-docs_en)##

* The build repo is defined in DEF-susemanager_docs
* Perform these steps on both, Head and 3.0 (set the OBS_REPO variable accordingly)


```
OBS_USER=keichwa
OBS_USER=jcayouette

Add for Head:
OBS_REPO=Devel:Galaxy:Manager:Head

Add for 3.0
OBS_REPO=Devel:Galaxy:Manager:3.0

Add for 3.1
OBS_REPO=Devel:Galaxy:Manager:3.1

daps -d DC-create-all package-src --set-date=$(date --iso) \
     --def-file DEF-susemanager-docs

# save old checkout
old home:$OBS_USER:branches:$OBS_REPO/susemanager-docs_en

osc -A https://api.suse.de bco $OBS_REPO susemanager-docs_en
cd home:$OBS_USER:branches:$OBS_REPO/susemanager-docs_en
cp ../../build/create-all/package/create-all_en_src_set.tar.bz2 .
osc vc -m "Update text and image files."
osc ci -m "update"

# check results; e.g. with:
osc pr

osc sr -m 'update'

```