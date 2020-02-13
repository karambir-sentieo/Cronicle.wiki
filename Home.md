### How to Apply Patch on server?
1. `git diff -u tag1..tag2 > mypatch.patch`
2. `patch -p1 -i mypatch.patch`