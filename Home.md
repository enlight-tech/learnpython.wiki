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


# How i fixed git error?

D:\LearnPython>git init
Initialized empty Git repository in D:/LearnPython/.git/

D:\LearnPython>git add helloworld.py

D:\LearnPython>git commit -m "first commit"

[master (root-commit) 06456a1] first commit

 1 file changed, 3 insertions(+)

 create mode 100644 helloworld.py

D:\LearnPython>git branch -M master

D:\LearnPython>git remote add origin https://github.com/enlight-tech/learnpython.git

D:\LearnPython>git push -u origin master

**remote: Permission to enlight-tech/learnpython.git denied to vidyasekaran.**

**fatal: unable to access 'https://github.com/enlight-tech/learnpython.git/': The requested URL returned error: 403**

D:\LearnPython>git push -u origin master

Enumerating objects: 3, done.

Counting objects: 100% (3/3), done.

Delta compression using up to 4 threads

Compressing objects: 100% (2/2), done.

Writing objects: 100% (3/3), 263 bytes | 87.00 KiB/s, done.

Total 3 (delta 0), reused 0 (delta 0)

To https://github.com/enlight-tech/learnpython.git
 * [new branch]      master -> master

Branch 'master' set up to track remote branch 'master' from 'origin'.

# Solution

Go to Windows Credentials Manager -> Add Generic add below

Internet or network address : git:https://github.com

User name  :  vidguru@rediffmail.com

Password   :  (Generate Token in github and add it here)

save and close

