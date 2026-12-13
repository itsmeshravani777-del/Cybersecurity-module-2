
# MODULE 02: LINUX, SECURITY TOOLS & RECONNAISSANCE

# PRACTICAL 02: LINUX USERS, GROUPS AND FILE PERMISSIONS

## 1. AIM

To understand Linux user accounts, groups, file ownership and permission management. To perform practical exercises using Linux commands such as whoami, id, groups, chmod, chown, stat and sudo.

## 2. INTRODUCTION

Linux is a multi-user operating system that allows multiple users to access system resources. Each user has a unique user ID and belongs to one or more groups.

Linux uses a permission-based security mechanism to control access to files and directories. These permissions help protect sensitive information and prevent unauthorized users from modifying important files.

Three main permission categories are:

- User (u): The owner of the file.
- Group (g): Users belonging to the associated group.
- Others (o): All other users on the system.

## 3. TYPES OF FILE PERMISSIONS

### A. Read (r)
- Numerical value: 4
- Allows users to view file contents.
- For directories, allows users to list directory entries, subject to other permissions.

### B. Write (w)
- Numerical value: 2
- Allows users to modify file contents.
- For directories, allows users to create, delete or rename entries, subject to other permissions.

### C. Execute (x)
- Numerical value: 1
- Allows users to execute a file when it is executable.
- For directories, allows users to access entries within the directory.

## 4. COMMANDS USED AND THEIR EXPLANATIONS

### 4.1 whoami

Command:
whoami

Purpose:
Displays the username of the currently logged-in user.

Security importance:
Helps identify which user account is executing a command.

### 4.2 id

Command:
id

Purpose:
Displays the UID, GID and group membership of the current user.

Important terms:
- UID: User Identification Number.
- GID: Group Identification Number.
- Groups: Groups associated with the user.

### 4.3 groups

Command:
groups

Purpose:
Displays the groups to which the current user belongs.

Security importance:
Group membership determines access to shared files and resources.

### 4.4 mkdir

Command:
mkdir -p Practical-02

Purpose:
Creates a new directory. The -p option also creates missing parent directories and avoids an error if the directory already exists.

### 4.5 touch

Command:
touch permission-demo.txt

Purpose:
Creates an empty file if it does not exist.

### 4.6 echo

Command:
echo "Linux File Permission Practical" > permission-demo.txt

Purpose:
Writes text into a file using output redirection.

The > operator creates or overwrites the destination file.

### 4.7 ls -l

Command:
ls -l

Purpose:
Displays files and directories with detailed information, including:
- File permissions.
- Number of links.
- Owner.
- Group.
- File size.
- Modification date.
- Filename.

Example:
-rw-r--r-- permission-demo.txt

This indicates that the owner has read and write permissions, while the group and others have read-only permissions.

### 4.8 chmod

Command:
chmod 600 permission-demo.txt

Purpose:
Changes file permissions.

Numerical permission values:

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

Examples:

- chmod 777: Full permissions for everyone.
- chmod 755: Owner has full permissions; group and others have read and execute permissions.
- chmod 644: Owner can read and write; group and others can only read.
- chmod 640: Owner can read and write; group can read; others have no access.
- chmod 600: Only the owner can read and write.

The three digits represent permissions for the owner, group and others, respectively.

### 4.9 Symbolic chmod

Examples:

- chmod u+x filename: Adds execute permission for the owner.
- chmod g-w filename: Removes write permission from the group.
- chmod o-r filename: Removes read permission from others.
- chmod u-r filename: Removes read permission from the owner.

Symbols:
- u: User/owner.
- g: Group.
- o: Others.
- +: Add permission.
- -: Remove permission.
- =: Set exact permission.

### 4.10 stat

Command:
stat permission-demo.txt

Purpose:
Displays detailed information about a file, including file size, permissions, ownership and timestamps.

### 4.11 chown

Command:
sudo chown username:groupname filename

Purpose:
Changes file ownership and group ownership.

Security importance:
Administrators use this command to manage ownership and control access to files and directories.

### 4.12 sudo

Command:
sudo -l

Purpose:
Displays commands that the current user is allowed to execute with elevated privileges.

Security importance:
Sudo allows authorized users to perform administrative tasks without continuously logging in as the root user.

## 5. PRACTICAL PROCEDURE

1. Open the Ubuntu terminal.
2. Execute whoami to identify the current user.
3. Execute id to inspect the UID, GID and group membership.
4. Execute groups to display group information.
5. Create a directory named Practical-02.
6. Navigate into the newly created directory.
7. Create a file named permission-demo.txt.
8. Add sample text using the echo command.
9. Execute ls -l to inspect the initial permissions.
10. Use chmod 600 to restrict access to the owner.
11. Use chmod 644 to provide read access to the group and others.
12. Use chmod 640 to remove access from others.
13. Practise symbolic permissions using u, g, o, + and -.
14. Use stat to inspect detailed file information.
15. Use chown to understand file ownership management.
16. Execute sudo -l to inspect administrative privileges.

## 6. OBSERVATIONS

- Successfully identified the current Linux user.
- Examined UID and GID information.
- Viewed the user's group membership.
- Created a directory and test file.
- Examined file permissions using ls -l.
- Modified permissions using numerical and symbolic methods.
- Inspected file ownership and metadata.
- Understood the use of sudo and chown.

## 7. SECURITY IMPORTANCE

Linux permissions provide an important layer of operating system security.

They help:
- Prevent unauthorized file access.
- Protect confidential information.
- Restrict modification of important files.
- Control access between different users.
- Maintain secure ownership of system resources.

Incorrect permission settings can expose sensitive information or allow unauthorized modifications. Therefore, permissions should follow the principle of least privilege.

## 8. RESULT

Successfully studied Linux users, groups, file ownership and permission management. Practised essential commands including whoami, id, groups, chmod, chown, stat and sudo.

## 9. CONCLUSION

This practical provided an understanding of Linux access control and user management. It demonstrated how file permissions and ownership help protect system resources from unauthorized access and modification.

These concepts form an important foundation for Linux system administration and cybersecurity operations.
