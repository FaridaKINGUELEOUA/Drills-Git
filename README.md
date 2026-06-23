# Drills-Git
```bash
1. Branching & The Golden Rule
Nettie King@Nettie-Win MINGW64 ~
$ git clone git@github.com:FaridaKINGUELEOUA/Drills-Git.git
Cloning into 'Drills-Git'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
Receiving objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)

Nettie King@Nettie-Win MINGW64 ~
$ echo "Test" >> README.md

Nettie King@Nettie-Win MINGW64 ~
$ cd Drills-Git

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (main)
$ git checkout dev
branch 'dev' set up to track 'origin/dev'.
Switched to a new branch 'dev'

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (dev)
$ git checkout -b feature/docs
Switched to a new branch 'feature/docs'

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (feature/docs)
$ echo "Test" >> README.md

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (feature/docs)
$ git push -u origin feature/docs
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: 
remote: Create a pull request for 'feature/docs' on GitHub by visiting:
remote:      https://github.com/FaridaKINGUELEOUA/Drills-Git/pull/new/feature/docs
remote: 
To github.com:FaridaKINGUELEOUA/Drills-Git.git
 * [new branch]      feature/docs -> feature/docs
branch 'feature/docs' set up to track 'origin/feature/docs'.

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (feature/docs)
$ git add README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (feature/docs)
$ git commit -m "Update on readme"
[feature/docs dc15212] Update on readme
 1 file changed, 1 insertion(+), 1 deletion(-)

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (feature/docs)
$ git push -u origin feature/docs
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), 267 bytes | 267.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:FaridaKINGUELEOUA/Drills-Git.git
   051c2ba..dc15212  feature/docs -> feature/docs
branch 'feature/docs' set up to track 'origin/feature/docs'.

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (feature/docs)
$ git checkout dev
Switched to branch 'dev'
Your branch is up to date with 'origin/dev'.

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (dev)
$ git add .

Nettie King@Nettie-Win MINGW64 ~/Drills-Git (dev)
$ git push
Everything up-to-date
```
