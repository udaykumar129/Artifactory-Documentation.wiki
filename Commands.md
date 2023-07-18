## Command to get the list of subfolder in local repo
`curl -u admin:Password1 "https://artifactory-west.keu.logistics.corp/artifactory/api/storage/docker-repo-snapshot-local/" | jq '.children[] | select(.folder == true) | .uri'| tr -d '\"'  > test123`

## Command to get the size of the subfolders in repo - Put the list in file and then run it
`for id in $(cat test123) ; do echo -n "$id\t" ; curl -u admin:Password1 "https://artifactory-west.keu.logistics.corp/artifactory/api/storage/docker-repo-snapshot-local$id?list&deep=1" -s | jq -c '[.files[].size] | add' | numfmt --to=iec ; done | sort -k2n`


## Command to list all the repositories of an artifactory
`curl -u admin:Password1 -X GET "https://artifactory-west.keu.logistics.corp/artifactory/api/repositories" | jq -r '.[].key'`

## Command to list the folders of repository

`curl -u admin:Password1 -X GET "https://artifactory-west.keu.logistics.corp/artifactory/api/storage/libs-snapshot-local" | jq '.children[] | select(.folder == true) | .uri'`

## Command to list all the files and its sizes in a repository by going inside each and every folder.

`curl -u admin:Password1 -X GET "https://artifactory-west.keu.logistics.corp/artifactory/api/storage/libs-snapshot-local?list&deep=1" | jq -r '.files[] | "\(.uri)\t\(.size)"' `


##  Commands to list the sizes of sub folders in descending order

* `curl -u admin:Password1 "https://artifactory.logistics.corp/artifactory/api/storage/docker-repo-local/" | jq '.children[] | select(.folder == true) | .uri'| tr -d '\"'  > test123`
* `for id in $(cat test123) ; do echo -n "$id\t" ; curl -u admin:Password1 "https://artifactory.logistics.corp/artifactory/api/storage/docker-repo-local$id?list&deep=1" -s | jq -c '[.files[].size] | add' | numfmt --to=iec ; done >> test124`
* `sort -k2 -rh test124 `
