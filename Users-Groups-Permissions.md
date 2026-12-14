:::writing{variant="document" id="73519"}
# Practical 02: Linux Users, Groups and File Permissions

## 1. Aim
To understand Linux user accounts, groups, file ownership and permissions and learn how to secure files against unauthorized access.

## 2. Introduction
Linux is a multi-user operating system that provides permission-based access control. It uses users, groups and file permissions to control access to system resources.

## 3. Commands and Explanations

| Command | Description |
|---|---|
| whoami | Displays the current username. |
| id | Displays user ID and group ID. |
| groups | Displays the groups associated with the current user. |
| who | Displays logged-in users. |
| ls -l | Displays file permissions and ownership. |
| chmod | Changes file permissions. |
| chown | Changes file ownership. |
| stat | Displays detailed file information. |
| sudo | Executes commands with elevated privileges. |
| cat | Displays file contents. |

## 4. Linux Permissions

Linux provides three basic permissions:

- Read (r): Allows reading file contents.
- Write (w): Allows modifying file contents.
- Execute (x): Allows executing a file.

Permissions are assigned to:

- User (u): File owner.
- Group (g): Associated group.
- Others (o): Other users.

## 5. Numeric Permissions

| Number | Permission |
|---|---|
| 0 | No permission |
| 1 | Execute |
| 2 | Write |
| 3 | Write and Execute |
| 4 | Read |
| 5 | Read and Execute |
| 6 | Read and Write |
| 7 | Read, Write and Execute |

Examples:

- chmod 700 file: Owner has full permissions.
- chmod 600 file: Owner can read and write.
- chmod 755 file: Owner has full permissions; others can read and execute.

## 6. Practical Procedure

1. Checked the current Linux username.
2. Identified user and group IDs.
3. Displayed associated groups.
4. Created a practice directory and file.
5. Examined file permissions using ls -l.
6. Changed permissions using chmod.
7. Studied file ownership using ls -l.
8. Examined detailed file information using stat.
9. Created a confidential text file.
10. Restricted access using chmod 600.
11. Verified the permissions and read the file.

## 7. Security Applications

- Protecting confidential files.
- Preventing unauthorized modifications.
- Managing user access.
- Restricting access to sensitive directories.
- Understanding administrator privileges.
- Applying the principle of least privilege.

## 8. Result
Successfully studied Linux users, groups, file ownership and permission management using practical terminal commands.

## 9. Conclusion
Linux permissions provide an important layer of operating system security. Understanding chmod, chown, sudo and user management helps administrators control access and protect sensitive information.
:::
