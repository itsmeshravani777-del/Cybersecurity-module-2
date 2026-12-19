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



-----------------------------------------------------------------------------------------
## step by step practical explanaition

## 1. Aim

To understand Linux user management, group management, file ownership and file permissions. To learn how Linux controls access to files and directories and how these security mechanisms help prevent unauthorized access.

---

## 2. Introduction to Linux User Management

Linux is a multi-user operating system. It allows multiple users to access the same system while maintaining separate accounts and access privileges.

Every Linux user has a unique User ID (UID). Linux uses users and groups to manage access to files, directories and system resources.

### Important Concepts

**1. User**

A user is an account that allows an individual or service to interact with the Linux operating system.

**2. Group**

A group is a collection of users. Groups simplify permission management by allowing multiple users to share access to resources.

**3. Root User**

The root user is the administrator account in Linux. It has extensive privileges to manage system configurations, users, files and software.

**4. Sudo**

Sudo stands for Superuser Do. It allows authorized users to execute commands with elevated privileges.

---

## 3. Understanding Linux User Information

### Step 1: Check the Current Username

Command:

```bash
whoami
```

Explanation:

The whoami command displays the username of the currently logged-in user.

Example Output:

```text
shravani
```

Use:

It helps identify which user account is currently executing commands.

### Step 2: Display User and Group Information

Command:

```bash
id
```

Explanation:

The id command displays the current user's UID, primary GID and supplementary group memberships.

Example Output:

```text
uid=1000(shravani) gid=1000(shravani) groups=1000(shravani)
```

Important terms:

- UID: Unique User ID.
- GID: Primary Group ID.
- Groups: Groups associated with the user.

### Step 3: Display User Groups

Command:

```bash
groups
```

Explanation:

Displays all groups to which the current user belongs.

Use:

Groups help administrators manage access to shared files and directories.

### Step 4: Display Logged-in Users

Command:

```bash
who
```

Explanation:

Displays information about users currently logged into the system.

Note:

The output may be empty if no other login sessions are active.

---

## 4. Understanding Linux File Permissions

Linux uses file permissions to control who can read, write or execute files.

There are three basic types of permissions.

| Permission | Symbol | Description |
|---|---|---|
| Read | r | Allows reading file contents. |
| Write | w | Allows modifying file contents. |
| Execute | x | Allows executing a file. |

### Permission Categories

Permissions are assigned to three categories:

1. User (u): The owner of the file.
2. Group (g): Users belonging to the associated group.
3. Others (o): All other users.

### Understanding Permission Structure

Example:

```text
-rwxr-xr--
```

Explanation:

- First character (-): Regular file.
- rwx: Owner permissions.
- r-x: Group permissions.
- r--: Other users' permissions.

For directories, execute permission allows users to access or traverse the directory.

---

## 5. Creating a Linux Practice Directory

### Step 1: Navigate to the Linux Fundamentals Directory

Command:

```bash
cd ~/Cybersecurity/Linux-Fundamentals
```

Explanation:

Moves to the Linux-Fundamentals directory inside the Cybersecurity repository.

### Step 2: Create a Practice Directory

Command:

```bash
mkdir Permission-Practice
```

Explanation:

Creates a directory named Permission-Practice.

### Step 3: Enter the Directory

Command:

```bash
cd Permission-Practice
```

Explanation:

Changes the current working directory to Permission-Practice.

### Step 4: Create a Practice File

Command:

```bash
touch security.txt
```

Explanation:

Creates an empty file named security.txt.

### Step 5: Check File Permissions

Command:

```bash
ls -l
```

Explanation:

Displays detailed information about files, including:

- Permissions.
- File owner.
- Group ownership.
- File size.
- Modification date.

---

## 6. Changing File Permissions Using chmod

The chmod command stands for Change Mode.

It is used to modify the permissions of files and directories.

### Understanding Numeric Permissions

Linux represents permissions using numbers.

| Number | Permission |
|---|---|
| 0 | No permissions |
| 1 | Execute |
| 2 | Write |
| 3 | Write + Execute |
| 4 | Read |
| 5 | Read + Execute |
| 6 | Read + Write |
| 7 | Read + Write + Execute |

The values are calculated as:

- Read = 4
- Write = 2
- Execute = 1

### Step 1: Give Full Permissions to the Owner

Command:

```bash
chmod 700 security.txt
```

Explanation:

- First digit (7): Owner gets read, write and execute.
- Second digit (0): Group gets no permissions.
- Third digit (0): Others get no permissions.

Expected permissions:

```text
-rwx------
```

### Step 2: Verify Permissions

Command:

```bash
ls -l security.txt
```

Explanation:

Displays the updated permissions of the file.

### Step 3: Use Symbolic Permissions

Add execute permission to the owner:

```bash
chmod u+x security.txt
```

Add read permission to the group:

```bash
chmod g+r security.txt
```

Remove read permission from others:

```bash
chmod o-r security.txt
```

Explanation:

- u = User.
- g = Group.
- o = Others.
- + = Add permission.
- - = Remove permission.
- x = Execute.
- r = Read.

---

## 7. Understanding File Ownership Using chown

The chown command stands for Change Owner.

It is used to change the ownership of files and directories.

### Step 1: Check Existing Ownership

Command:

```bash
ls -l security.txt
```

Explanation:

Displays the file owner and associated group.

### Step 2: Check Detailed File Information

Command:

```bash
stat security.txt
```

Explanation:

Displays detailed information, including:

- File size.
- File type.
- Permissions.
- Owner.
- Group.
- Access time.
- Modification time.
- Change time.

### Step 3: Understand Ownership Modification

General syntax:

```bash
sudo chown username:groupname filename
```

Example:

```bash
sudo chown root:root security.txt
```

Explanation:

- sudo: Executes the command with elevated privileges.
- chown: Changes ownership.
- root:root: Specifies the new owner and group.
- security.txt: Specifies the target file.

Important:

The example above changes ownership to root. It is provided to understand the syntax. It is not necessary to execute it during this practical.

---

## 8. Understanding Administrator Privileges Using sudo

The sudo command allows authorized users to execute administrative commands.

### Step 1: Check Current User

Command:

```bash
whoami
```

### Step 2: Update Package Information

Command:

```bash
sudo apt update
```

Explanation:

- sudo: Runs the command with elevated privileges.
- apt: Ubuntu package management utility.
- update: Refreshes the available package information.

Security Importance:

Administrative privileges should be used carefully because they allow changes to important system resources.

---

## 9. Creating and Securing a Confidential File

This exercise demonstrates how Linux permissions protect sensitive information.

### Step 1: Create a Confidential File

Command:

```bash
echo "Cybersecurity Practical 02" > confidential.txt
```

Explanation:

- echo: Displays text.
- >: Redirects output into a file, replacing existing contents.
- confidential.txt: Name of the created file.

### Step 2: Apply Restricted Permissions

Command:

```bash
chmod 600 confidential.txt
```

Explanation:

- Owner: Read and write permissions.
- Group: No permissions.
- Others: No permissions.

Expected permissions:

```text
-rw-------
```

### Step 3: Verify the Permissions

Command:

```bash
ls -l confidential.txt
```

Explanation:

Checks whether the file permissions have been successfully modified.

### Step 4: Read the Confidential File

Command:

```bash
cat confidential.txt
```

Expected Output:

```text
Cybersecurity Practical 02
```

This demonstrates how file permissions restrict access to confidential information.

---

## 10. Important Linux Permission Commands

| Command | Purpose |
|---|---|
| chmod 755 file | Owner gets full permissions; others get read and execute. |
| chmod 700 file | Only owner gets full permissions. |
| chmod 600 file | Only owner gets read and write permissions. |
| chmod 644 file | Owner gets read and write; others get read. |
| chmod u+x file | Adds execute permission to owner. |
| chmod g+r file | Adds read permission to group. |
| chmod o-r file | Removes read permission from others. |
| chown user file | Changes file owner. |
| chown user:group file | Changes owner and group. |
| ls -l | Displays permissions and ownership. |
| stat file | Displays detailed file information. |

Note: Execute permission on a regular file allows execution only when the file is a valid executable or script.

---

## 11. Security Applications of Linux Permissions

Linux permissions are important in cybersecurity because they help protect system resources.

### 1. Confidentiality

Restricting access prevents unauthorized users from reading sensitive files.

### 2. Integrity

Write permissions control who can modify files.

### 3. Access Control

Users and groups help administrators manage access to resources.

### 4. Least Privilege Principle

Users should receive only the permissions required to perform their tasks.

### 5. System Protection

Restricting access to system files reduces the risk of accidental or unauthorized modifications.

---

## 12. Common Mistakes and Precautions

1. Avoid using sudo unnecessarily.
2. Do not assign 777 permissions to sensitive files.
3. Always verify permission changes using ls -l.
4. Check file ownership before modifying it.
5. Avoid changing permissions of important system directories.
6. Do not execute unfamiliar commands without understanding them.
7. Use the principle of least privilege.

