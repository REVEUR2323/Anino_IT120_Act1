jeah@LAPTOP-U38CEN99 MINGW64 ~
$ cd OneDrive\Desktop\Anino_IT120_Act1
bash: cd: OneDriveDesktopAnino_IT120_Act1: No such file or directory

jeah@LAPTOP-U38CEN99 MINGW64 ~
$ cd Onedrive

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive
$ cd Desktop

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop
$ cd Anino_IT120_Act1

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ ls

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ touch Profile.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ touch Education.txt Background.txt Readme.txt test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt  test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ nano Profile.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ nano Education.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ nano Background.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ nano Test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1
$ git init
Initialized empty Git repository in C:/Users/jeah/OneDrive/Desktop/Anino_IT120_Act1/.git/

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (master)
$ git add .
warning: in the working copy of 'Background.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Education.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'Profile.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'test.py', LF will be replaced by CRLF the next time Git touches it

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (master)
$ git commit -m "initialize all file"
[master (root-commit) c717cef] initialize all file
 5 files changed, 15 insertions(+)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (master)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt  test.py
























Aborting commit due to empty commit message.

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B1)
$ git commit -m "added file in Profile.txt"
[Anino-B1 f09f748] added file in Profile.txt
 1 file changed, 8 insertions(+)

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B1)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt  test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B1)
$ nano Profile.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B1)
$ git checkout master
Switched to branch 'master'

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (master)
$ nano Profile.txt
























Aborting commit due to empty commit message.

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B2)
$

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B2)
$ git commit -m "added file in education.txt"
[Anino-B2 139c831] added file in education.txt
 1 file changed, 4 insertions(+)

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B2)
$ git checkout master
Switched to branch 'master'

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (master)
$ git checkout -b Anino-B3
Switched to a new branch 'Anino-B3'

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ nano Background.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git init
Reinitialized existing Git repository in C:/Users/jeah/OneDrive/Desktop/Anino_IT120_Act1/.git/

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git add .
warning: in the working copy of 'Background.txt', LF will be replaced by CRLF the next time Git touches it

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git rm Test.py
fatal: pathspec 'Test.py' did not match any files

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt  test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ rm test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git add .

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git init
Reinitialized existing Git repository in C:/Users/jeah/OneDrive/Desktop/Anino_IT120_Act1/.git/

jeah@LAPTOP-U38CEN99 MINGW64 ~/Onedrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git commit -m "added file in background.txt and removed test.py
> git commit -m "added file in background.txt and removed test.py"
> ls
>
> ls
> git commit -m "added and remove file"
>
 
 jeah@LAPTOP-U38CEN99 MINGW64 ~
$ cd OneDrive

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive
$ cd Desktop

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop
$ cd Anino_IT120_Act1

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ nano Background.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ nano Education.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ nano Profile.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ nano Profile.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git init
Reinitialized existing Git repository in C:/Users/jeah/OneDrive/Desktop/Anino_IT120_Act1/.git/

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git add .

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git commit -m "added"
[Anino-B3 505a2e2] added
 3 files changed, 4 insertions(+), 3 deletions(-)
 delete mode 100644 test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B3)
$ git checkout master
Switched to branch 'master'

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (master)
$ git checkout -b Anino-B4
Switched to a new branch 'Anino-B4'

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B4)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt  test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B4)
$ rm test.py

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B4)
$ ls
Background.txt  Education.txt  Profile.txt  Readme.txt

jeah@LAPTOP-U38CEN99 MINGW64 ~/OneDrive/Desktop/Anino_IT120_Act1 (Anino-B4)
$ nano Readme.txt


