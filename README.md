# Security audit: grassmunk/Chicago95

Date: 2026-12-06 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 32 issue(s): 32 high.

## Findings

### 1. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1054

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
write_conf = open(cursor_src_folder+pointers[current_cursor]+".conf", 'w')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 2. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1057

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
ani_readme = open(cursor_src_folder+pointers[current_cursor]+".info", 'w')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 3. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1080

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(cursor_src_folder+cur_filename+".cur","wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 4. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1093

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(cursor_src_folder+cur_filename+".cur","wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 5. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1113

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(cursor_src_folder+pointers[current_cursor]+".cur","wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 6. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1118

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
write_conf = open(cursor_src_folder+pointers[current_cursor]+".conf", 'w')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 7. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1131

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
with open(self.folder_names['cursors']+"index.theme", 'w') as configfile:
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 8. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1172

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
fileh = open(gtk_css+"~","r")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 9. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1261

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
fileh = open(themerc+"~","r")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 10. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1297

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
with open(self.folder_names['theme']+"index.theme", 'w') as configfile:
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 11. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1348

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(theme_screensaver[:-3]+"sh","w")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 12. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 1526

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
with open(self.folder_names['sounds']+"index.theme", 'w') as configfile:
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 13. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 2090

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(folder + filename,"wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 14. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 2199

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(folder + filename,"wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 15. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/pluslib.py` line 3239

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
fileh = open(gtk_menu+"~","r")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 16. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 252

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
X = Image.open(share_dir+"/assets/X.png").convert('RGBA')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 17. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 318

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
self.my_computer = Image.open(share_dir+"/assets/my_computer~.png").convert('RGBA')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 18. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 323

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
self.network_neighborhood = Image.open(share_dir+"/assets/network_neighborhood~.png").convert('RGBA')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 19. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 328

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
self.recycle_bin_empty = Image.open(share_dir+"/assets/recycle_bin_empty~.png").convert('RGBA')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 20. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 831

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(work_dir+"/tmp_"+icon_filename,"wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 21. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 856

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
icon_image =  Image.open(ico_name+".png").convert('RGBA')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 22. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 859

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
icon_image =  Image.open(share_dir+"/assets/" + ico_name+"~.png").convert('RGBA')
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 23. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 1110

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(work_dir+"/"+cur_filename+".cur","wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 24. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 1120

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(work_dir+"/"+cur_filename+".cur","wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 25. [HIGH] Path traversal via unsanitized input

**CWE-22** | `Plus/PlusGUI.py` line 1137

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
f = open(work_dir+"/"+current_cursor+".cur","wb")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 26. [HIGH] Path traversal via unsanitized input

**CWE-22** | `installer.py` line 397

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
prompts_file = open(running_folder+"/Extras/DOSrc", "r")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 27. [HIGH] Path traversal via unsanitized input

**CWE-22** | `installer.py` line 415

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
prompts_file = open(running_folder+"/Extras/ZSHDOSrc", "r")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 28. [HIGH] Path traversal via unsanitized input

**CWE-22** | `installer.py` line 451

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
subprocess.Popen(["mousepad", running_folder+"/Extras/post_install.txt"])
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 29. [HIGH] DOM XSS via innerHTML

**CWE-79** | `Lightdm/Chicago95/js/main.js` line 10

Setting innerHTML with user data allows script injection in other users' browsers.

```
message.innerHTML = text;
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 30. [HIGH] DOM XSS via innerHTML

**CWE-79** | `Lightdm/Chicago95/js/main.js` line 128

Setting innerHTML with user data allows script injection in other users' browsers.

```
el.innerHTML = lightdm.hostname;
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 31. [HIGH] DOM XSS via innerHTML

**CWE-79** | `Lightdm/Chicago95/js/main.js` line 139

Setting innerHTML with user data allows script injection in other users' browsers.

```
el.innerHTML = dateString;
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 32. [HIGH] DOM XSS via innerHTML

**CWE-79** | `Lightdm/Chicago95/js/main.js` line 158

Setting innerHTML with user data allows script injection in other users' browsers.

```
el.innerHTML = '';
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---
