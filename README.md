# 5.4 🧪 Lab Instructions — Special Directories and Files

---

>💬 \*\*Tip:\*\* Paste this study guide into ChatGPT and ask for \*\*more instructions\*\* by specifying:  
>- “Provide step-by-step lab instructions for this objective.”  
>- “Include which Linux distro to use (Debian/Ubuntu or RHEL/Fedora).”  
>- “Show examples of installing, verifying, and managing desktop and server applications.”  
>- “Include minimal command-line practice for package management and development tools.”  
>- “Focus only on what is most important for passing the LPI Linux Essentials exam.”  

>This will prompt ChatGPT to give \*\*practical, exam-focused lab steps\*\* for each section.

---

**Objective:** Practice using temporary directories, creating symbolic links, and understanding the sticky bit on Linux.

---

### Instructions

1. **📂 Explore temporary directories**  
   - List contents of `/tmp/` and `/var/tmp/`:  
     `ls -la /tmp/`  
     `ls -la /var/tmp/`  
   - ✅ Observe differences: `/tmp/` files are usually cleared on reboot, `/var/tmp/` persists.

2. **🔒 Apply the sticky bit to a shared directory**  
   - Create a shared directory: `sudo mkdir /tmp/shared`  
   - Set sticky bit: `sudo chmod +t /tmp/shared`  
   - ✅ Verify with: `ls -ld /tmp/shared`  
     - Sticky bit is shown as `t` in the permission string.  
   - 🔍 Test behavior:  
     - As one user, create a file in `/tmp/shared`.  
     - As another user, attempt to delete it. Only the owner can delete.

3. **🔗 Create symbolic (soft) links**  
   - Create a sample file: `echo "Hello" > /tmp/file.txt`  
   - Create symbolic link: `ln -s /tmp/file.txt /tmp/link.txt`  
   - ✅ Verify link with: `ls -l /tmp/`  
     - Note that `link.txt -> /tmp/file.txt` indicates the link target.

4. **📂 Use ls -d to inspect directories and links**  
   - Run: `ls -ld /tmp/file.txt /tmp/link.txt /tmp/shared`  
   - ✅ Observe that `ls -d` shows directory info and symbolic link targets, not contents.

5. **💡 Practice tasks**  
   - Create additional temporary files in `/tmp/` and `/var/tmp/`.  
   - Create symbolic links for files and directories.  
   - Apply sticky bit to another directory and test deletion restrictions.  
   - Use `ls -ld` to inspect all files, directories, and links.
