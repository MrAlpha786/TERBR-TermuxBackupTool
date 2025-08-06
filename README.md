# TERBR - A TERMUX BACKUP/RESTORE TOOL

### Created by [MrAlpha786](https://github.com/MrAlpha786)

_Backup Termux and Restore with just one command. Choose a directory to save backup and easily find them._

## Installation

Just enter following command:

Install __pigz__(recommended) to reduce time in backup and restore

```bash
wget https://raw.githubusercontent.com/MrAlpha786/TERBR-TermuxBackupTool/master/terbr && chmod u+x terbr && mv terbr $PREFIX/bin/
```

or

```bash
curl -O https://raw.githubusercontent.com/MrAlpha786/TERBR-TermuxBackupTool/master/terbr && chmod u+x terbr && mv terbr $PREFIX/bin/
```
## Usage
Run
```bash
terbr
```
for detailed usage

echo -e "Usage: $(basename $0) -[hvVbr] "
  echo -e "Create Termux Backup and Restore it.\n"
  echo -e "    -b           Take backup"
  echo -e "    -r [FILE]    Restore backup"
  echo -e "    -p           List Installed Packages"
  echo -e "    -v           Verbose output"
  echo -e "    -h           Print usage"
  echo -e "    -V           Print version"
