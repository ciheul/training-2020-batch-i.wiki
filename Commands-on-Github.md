* Clone new repository
```
$ git clone REPOSITORY_URL

contoh REPOSITORY_URL := https://github.com/ciheul/training-2020-batch-i.git
$ git clone https://github.com/ciheul/training-2020-batch-i.git
```
* Pull / Update to newest state of repository
```
$ git pull origin BRANCH

// contoh BRANCH := release-0.1
$ git pull origin release-0.1
```


* create new branch
```
$  git checkout -b GITHUB_TASK_ID_NUMBER_DESCR

// contoh GITHUB_TASK_ID_NUMBER_DESCR := #3_form_isi_content
$ git checkout -b #3_form_isi_content
```

* check active branch
```
$  git status
```

* add changing files you want to commit/push
```
$ git add path/to/file
```

* commit task

```
$ git commit -m "#{github_task_id_number} write your message"

// contoh : #3 Menambahnakn form untuk mengisi content
$ git commit -m "#3 Menambahnakn form untuk mengisi content"
```

* push task on new branch
```
$ git push origin GITHUB_TASK_ID_NUMBER_DESCR

// contoh GITHUB_TASK_ID_NUMBER_DESCR := #3_form_isi_content
$ git push origin -b #3_form_isi_content
```

* set back to base development branch 
```
$ git checkout MASTER_BRANCH

// contoh MASTER_BRANCH := release-0.1
$ git checkout release-0.1
```

* pull again.. make sure get the latest version
```
$ git pull origin MASTER_BRANCH

// contoh MASTER_BRANCH := release-0.1
$ git pull origin release-0.1
```

* merge newly pushed branch to base development branch
```
$ git merge --no-ff GITHUB_TASK_ID_NUMBER_DESCR

// contoh GITHUB_TASK_ID_NUMBER_DESCR := #3_form_isi_content
$ git merge --no-ff -b #3_form_isi_content
```

* push merged branch
```
$ git push origin MASTER_BRANCH

// contoh MASTER_BRANCH := release-0.1
$ git push origin release-0.1

```