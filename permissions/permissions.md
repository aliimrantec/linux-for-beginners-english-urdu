# Day 3 - Linux Permissions (Step-by-Step Beginner Guide)

This file is written like real practice notes while learning Linux.

---

## 1. Users and Groups

Check current user:
$ whoami
> shows your current logged-in username

Check groups:
$ groups
> shows all groups you belong to

Detailed info:
$ id
> shows UID, GID and group list

---

## 2. File Permissions

Create file:
$ touch test.txt
$ ls -l test.txt

Example output:
-rw-r--r-- 1 user user 0 Jun 8 12:00 test.txt

---

### Permission Meaning

r = read
w = write
x = execute

Owner | Group | Others
rwx   | r-x   | r--

---

### Numeric Permissions

777 → full access (unsafe)
755 → owner full, others read+execute
644 → owner read/write, others read only
700 → only owner access

Commands:

$ chmod 777 test.txt
$ chmod 644 test.txt
$ chmod 700 test.txt

Check:
$ ls -l

---

## 3. Symbolic chmod

Format:
chmod [u/g/o/a][+/-/=][rwx] file

Examples:

$ chmod u+x test.txt   # owner can execute
$ chmod g-w test.txt   # remove write from group
$ chmod o+r test.txt   # others can read
$ chmod a=r test.txt   # everyone read only

---

## 4. Ownership (chown)

Change owner:
$ sudo chown $(whoami) test.txt

Change owner + group:
$ sudo chown $(whoami):$(whoami) test.txt

Check:
$ ls -l

---

## 5. sudo (Admin Access)

Example:
$ sudo apt update

Used when system needs admin permission.

---

## 6. Practice Flow (IMPORTANT)

$ mkdir permission_lab
$ cd permission_lab

$ touch test.txt
$ ls -l

$ chmod 777 test.txt
$ chmod 644 test.txt
$ chmod 700 test.txt

$ chmod u+x test.txt
$ chmod g-w test.txt
$ chmod o+r test.txt

$ sudo chown $(whoami) test.txt

$ ls -l

---

End of Day 3
