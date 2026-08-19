
| cmd      | Description                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------ |
| `ls -lh` | list the permissions of all files in the directory like read, write, execute                                 |
| `su`     | when using `su` to switch to "user2", our new session drops us into our previous user's home directory.      |
| `su -l`  | Where now, after using `-l`, our new session has dropped us into the home directory of "user" automatically. |
### Understanding File Permissions in Numeric Format

### `rwxrwxrwx`

|Section|Applies To|Example|
|---|---|---|
|First 3|Owner|`rwx`|
|Next 3|Group|`rwx`|
|Last 3|Others|`rwx`|
- `r` = read
- `w` = write
- `x` = execute

| Permission    | Value |
| ------------- | ----- |
| Read (`r`)    | 4     |
| Write (`w`)   | 2     |
| Execute (`x`) | 1     |

### Example: `rwxrwxrwx`

Break it down:

| Group  | Permissions | Calculation | Value |
| ------ | ----------- | ----------- | ----- |
| Owner  | `rwx`       | 4 + 2 + 1   | 7     |
| Group  | `rwx`       | 4 + 2 + 1   | 7     |
| Others | `rwx`       | 4 + 2 + 1   | 7     |
### More Common Examples

| Symbolic    | Numeric | Meaning                                              |
| ----------- | ------- | ---------------------------------------------------- |
| `rwxr-xr-x` | 755     | Owner can do everything, others can read and execute |
| `rw-r--r--` | 644     | Owner can read/write, others can only read           |
| `rwx------` | 700     | Only the owner has access                            |
### Why This Matters

Understanding numeric permissions is important because:

- Many Linux commands use numeric values (e.g. `chmod 755 file`)
- You can quickly identify security risks
- You can control who can access sensitive files

For example:

```bash
chmod 750 system_overview.txt
```

This means:

- Owner: full access
- Group: read + execute
- Others: no access