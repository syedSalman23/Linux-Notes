
# Linux Hard Links and Symbolic Links

## 1. Introduction

Linux supports two important types of file links:

1. Hard links
2. Symbolic links (soft links)

A link allows you to access a file through another directory entry or path.

Understanding links is useful when managing application files, shared resources, software versions, and log files.

## 2. What Is an Inode?

Before understanding links, we need to understand an inode.

An inode is a filesystem data structure that stores information about a file.

It contains metadata such as:

- File permissions
- File owner
- File group
- File size
- Timestamps
- Pointers to file data blocks
- Link count

An inode does not normally store the filename.

The filename is stored in a directory entry that points to the inode.

Check inode information:

```bash
ls -i file.txt
```

Display detailed inode information:

```bash
stat file.txt
```

## 3. What Is a Hard Link?

A hard link is another directory entry that points to the same inode as an existing file.

This means multiple filenames can refer to the same underlying file data.

Example:

```text
file1.txt ─────┐
               |
               v
            Inode 1001
               |
               v
            File Data
               ^
               |
file2.txt ─────┘
```

Both filenames refer to the same inode.

### Create a Hard Link

First, create a file:

```bash
echo "Hello Linux" > original.txt
```

Create a hard link:

```bash
ln original.txt hardlink.txt
```

Check inode numbers:

```bash
ls -li original.txt hardlink.txt
```

Both files should have the same inode number.

### Modify the Original File

```bash
echo "Learning hard links" >> original.txt
```

Read the hard link:

```bash
cat hardlink.txt
```

You will see the updated content because both names refer to the same underlying file.

### Remove the Original Filename

```bash
rm original.txt
```

Read the remaining hard link:

```bash
cat hardlink.txt
```

The file data remains accessible through `hardlink.txt`.

The inode and file data are released only when the link count reaches zero and no process is still using the file.

## 4. What Is a Symbolic Link?

A symbolic link, also called a soft link, is a special file that stores a pathname pointing to another file or directory.

Unlike a hard link, a symbolic link has its own inode.

Example:

```text
symlink.txt
     |
     v
Stores path: original.txt
     |
     v
original.txt
     |
     v
Inode 1001
     |
     v
File Data
```

### Create a Symbolic Link

Create an original file:

```bash
echo "Hello Linux" > original.txt
```

Create a symbolic link:

```bash
ln -s original.txt symlink.txt
```

Check the link:

```bash
ls -l symlink.txt
```

Expected output will look similar to:

```text
lrwxrwxrwx 1 ubuntu ubuntu 12 Dec 23 10:00 symlink.txt -> original.txt
```

The arrow shows the target path.

### Read the Symbolic Link

```bash
cat symlink.txt
```

The command follows the link and displays the target file's contents.

### Modify the Target File

```bash
echo "Learning symbolic links" >> original.txt
```

Read the symbolic link again:

```bash
cat symlink.txt
```

The updated content is visible through the link.

### Remove the Original File

```bash
rm original.txt
```

Now try:

```bash
cat symlink.txt
```

The symbolic link is broken because its target no longer exists.

This is called a dangling symbolic link.

The link itself still exists.

## 5. Hard Link vs Symbolic Link

| Feature | Hard Link | Symbolic Link |
|---|---|---|
| Inode | Same inode as target | Has its own inode |
| Points to | File inode | Pathname |
| Can link directories | Normally not allowed for users | Yes |
| Can cross filesystems | No | Yes |
| Works if original filename is removed | Yes, if another hard link remains | Only if its target path still resolves |
| Can become dangling | No, not while its inode remains accessible through a hard link | Yes |
| Common command | `ln` | `ln -s` |

Important:

A hard link cannot normally be created across different filesystems because inode numbers are filesystem-specific.

## 6. Important Commands

### Display inode numbers

```bash
ls -i
```

### Display detailed file information

```bash
stat file.txt
```

### Create a hard link

```bash
ln source.txt hardlink.txt
```

### Create a symbolic link

```bash
ln -s source.txt symlink.txt
```

### Display symbolic link target

```bash
readlink symlink.txt
```

### Display the resolved target path

```bash
readlink -f symlink.txt
```

### Find symbolic links

```bash
find . -type l
```

### Remove a symbolic link

```bash
rm symlink.txt
```

This removes the link, not its target.

### Check link count

```bash
stat file.txt
```

Look for the `Links` field.

## 7. Relative and Absolute Symbolic Links

Symbolic links can store either relative or absolute target paths.

### Relative Symbolic Link

```bash
ln -s ../shared/config.conf config-link
```

The target is resolved relative to the directory containing the symbolic link.

### Absolute Symbolic Link

```bash
ln -s /etc/hostname hostname-link
```

The link points to an absolute path.

### Important Difference

If you move a relative symbolic link to another directory, its target may no longer resolve.

An absolute symbolic link continues to refer to the same absolute pathname, provided that pathname still exists.

## 8. Practical DevOps Scenario

Imagine you have two versions of an application:

```text
/opt/myapp/
├── releases/
│   ├── v1/
│   └── v2/
└── current -> releases/v1
```

The application runs through the `current` symbolic link.

Initially:

```text
current -> releases/v1
```

After deploying version 2, you can update the link:

```bash
ln -sfn releases/v2 /opt/myapp/current
```

Now:

```text
current -> releases/v2
```

The application can use the new release path.

Important:

This command updates the symbolic link. It does not restart the application or guarantee that the application will switch versions safely. Production deployments need an appropriate application reload or restart strategy and validation.

## 9. Practical Exercises

Perform these exercises inside a separate practice directory.

Create a practice directory:

```bash
mkdir -p ~/linux-link-lab
cd ~/linux-link-lab
```

### Exercise 1: Create an original file

```bash
echo "Linux hard link practice" > original.txt
```

### Exercise 2: Create a hard link

```bash
ln original.txt hardlink.txt
```

### Exercise 3: Compare inode numbers

```bash
ls -li original.txt hardlink.txt
```

Question: Are both inode numbers the same?

### Exercise 4: Modify the original file

```bash
echo "New content" >> original.txt
```

Check the hard link:

```bash
cat hardlink.txt
```

Question: Can you see the new content?

### Exercise 5: Create a symbolic link

```bash
ln -s original.txt symlink.txt
```

Check it:

```bash
ls -l symlink.txt
```

### Exercise 6: Compare inode numbers

```bash
ls -li original.txt symlink.txt
```

Question: Are the inode numbers the same?

### Exercise 7: Check the symbolic link target

```bash
readlink symlink.txt
```

### Exercise 8: Remove the original filename

```bash
rm original.txt
```

Check the hard link:

```bash
cat hardlink.txt
```

Question: Does the hard link still work?

Check the symbolic link:

```bash
cat symlink.txt
```

Question: What happens now?

### Exercise 9: Check link information

```bash
stat hardlink.txt
stat symlink.txt
```

Compare their inode numbers and link counts.

## 10. Interview Questions

**Q1. What is an inode in Linux?**

An inode is a filesystem data structure that stores file metadata and references to the file's data blocks.

**Q2. What is a hard link?**

A hard link is another directory entry that points to the same inode as an existing file.

**Q3. What is a symbolic link?**

A symbolic link is a special file that stores a pathname pointing to another file or directory.

**Q4. What is the difference between hard links and symbolic links?**

Hard links share the same inode. Symbolic links have their own inode and point to a pathname.

**Q5. Can a hard link point to a directory?**

Normally, users cannot create hard links to directories because of filesystem consistency concerns.

**Q6. Can symbolic links point to directories?**

Yes. Symbolic links can point to files and directories.

**Q7. What happens when the original file is deleted?**

A hard link continues to access the file data if another hard link remains.

A symbolic link becomes dangling if its target pathname no longer resolves.

**Q8. Can hard links cross filesystems?**

No. Hard links cannot cross filesystem boundaries.

**Q9. Can symbolic links cross filesystems?**

Yes. Symbolic links can point to paths on different filesystems.

**Q10. Which command creates a symbolic link?**

```bash
ln -s target link-name
```

**Q11. How do you check the inode number of a file?**

```bash
ls -i file.txt
```

**Q12. What is a dangling symbolic link?**

It is a symbolic link whose target pathname no longer resolves to an existing file or directory.

## 11. Key Takeaways

- An inode stores file metadata and references to file data.
- A hard link is another name for the same inode.
- A symbolic link stores a pathname.
- Hard links share the target inode.
- Symbolic links have their own inode.
- Hard links cannot cross filesystems.
- Symbolic links can cross filesystems.
- Removing a hard link does not necessarily remove the file data.
- Removing a symbolic link does not remove its target.
- Symbolic links are useful for application version management.

## 12. Completion Checklist

- [ ] Understand inodes.
- [ ] Understand hard links.
- [ ] Understand symbolic links.
- [ ] Create a hard link.
- [ ] Create a symbolic link.
- [ ] Compare inode numbers.
- [ ] Understand dangling symbolic links.
- [ ] Practice `ln`, `readlink`, `stat`, and `ls -i`.
- [ ] Complete the practical exercises.
- [ ] Answer the interview questions.

## Next Topic

**Linux Note 08 – File Compression and Archiving**
