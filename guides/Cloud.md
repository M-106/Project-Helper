# Cloud

[<img align="right" width=150px src='../res/rackete_2.png'></img>](../README.md)

This is a helper for Cloud-Systems. Use it as reference.

Table of Contents:
- [Up-/Downloading big or many Files](#up-downloading-big-or-many-files)
- [GitHub Backup](#github-backup)



<br><br>

---

### Up-/Downloading big or many Files

Cloud-Systems are great, they make your files accessable over multiple devices and automatically make Backups of important files and promise that internally your data is saved safely and with backups.<br>
You upload every image and maybe project files and on some point you might want to store them on a local storage and then you notice that download many files or/and big files is a huge problem and most likely does not work because of timeouts and other problems...it just not works. The same applies to uploading.<br>
But what does this cloud storage is good for when big data can only be accessed in small groups? Donwloading all your pictures would takes several days or weeks with such a method.

Maybe there are multiple solutions but I found following solution pretty comfortable. We use a software which controls and watch on the download or upload and handles the re-up-/download, so that we can upload and download big and many files.

I used the `rclone` software for that. As said, there might be other software and other methods to do, and it might be clever to inform yourself if there is now a better solution, but now let me introduce you to `rclone` and how you can use it.

Here it is with the example of OneDrive.

1. Installation
    - Donwload the execution file from https://rclone.org/downloads/ and unpack it to `C:\rclone` or whever you want to have it -> Your `Arch-OS` can be found in Your `Settings > System > Devicespecifications > Systemtype` (64-bit...) and there is also the processor name/brand. Else you can also check your system with [HWiNFO](https://www.hwinfo.com/download/). + Add the folder-path to rclone to the `path` directions in your systemvariables so that windows will find rclone.
    - Or on Linux: `curl https://rclone.org/install.sh | sudo bash`
    - Check installation with opening your CMD and type `rclone --version`
2. Setup OneDrive
    - Start your CMD and type `rclone config`
    - Choose `n` (create new remote) from the menu which opened
    - name it `onedrive` or something like that
    - Choose `Microsoft OneDrive` as storage
    - Follow the *authentification* (most likely brwoser opens, ...)
    - Save, and finish is the setup
    - Test it with listing your files: `rclone ls onedrive:`
3. Upload
    ```bash
    rclone copy "C:\my_folder" onedrive:BackupOrdner --progress --transfers=8 --checkers=16 --copy-links --create-empty-src-dirs
    ```
    - `copy` = transfer data (without deleting the original) -> in this case: upload/download 
    - `"C:\my_folder"` = source folder
    - `onedrive:BackupOrdner` = target folder
    - `--progress` = progress view
    - `--transfers=8` = how many files at the same time should be uploaded
    - `--checkers=16` = how many checks are allowed to run at one time
    - Example:
        ```bash
        rclone copy "D:\BACKUP\GitHub\2026_01_05 GitHub" "onedrive:BACKUP/Github/2025_01_05 Github" --progress --transfers=8 --checkers=16 --copy-links --create-empty-src-dirs
        ```
4. Download
    ```bash
    rclone copy onedrive:BackupOrdner "C:\my_folder" --progress --transfers=8 --checkers=16 --copy-links --create-empty-src-dirs
    ```
    Example OneDrive Full backup:
    ```bash
    rclone copy "onedrive:" "G:/2026-01-06 OneDrive (rclone)" --progress --transfers=8 --checkers=16 --copy-links --create-empty-src-dirs --exclude "Persönlicher Tresor/**"
    ```
5. Synchronize (make the target same as the source, therefore delete/add files until it is equal to the source)
    ```bash
    rclone sync "C:\my_folder" onedrive:BackupOrdner --progress --transfers=8 --checkers=16
    ```
    For that you can add `--dry-run` to just show you what would be changed without really doing it.
6. Synchronize but without deleting something
    ```bash
    rclone copy "C:\Bilder" "onedrive:Bilder" --update --progress --transfers=8 --checkers=16

    rclone copy "onedrive:Bilder" "C:\Bilder" --update --progress --transfers=8 --checkers=16
    ```
    This will only copy all new files and replace files via the time-stamp else no deletion will happen. Both folders contain at the end the same content.



<br><br>

---

### GitHub Backup

To create a backup from GitHub you should [install the github cli](https://cli.github.com/) (check it with `gh --version`), and run following in a terminal (maybe git bash) to login `gh auth login` (check it with `gh auth status`).

Next create a backup-github.sh, maybe via git bash `touch backup-github.sh` and then put following code:
```bash
# Run me in git bash: TARGET_DIR="/f/backup/2026_12-github_m-106" && bash backup-github.sh 2>&1 | tee "$TARGET_DIR/backup.log"

#!/usr/bin/env bash
set -euo pipefail

TARGET_DIR="/f/backup/2026_12-github_m-106"
# TARGET_DIR="/c/Users/tobia/github-backup"
mkdir -p "$TARGET_DIR"

# Einzelne Repositories überspringen (Format: "Owner/RepoName")
SKIP_REPOS=(
  "M-106/ONLY_FORK_UnrealEngine"
  "M-106/Project-Lake"
  "M-106/ONLY_FORK_sage"
)

# Ganze Organisationen überspringen (Format: "OrgName")
SKIP_ORGS=(
  "EpicGames"
  "HSO-swehr"
  "goava-ai"
  # "KI-Bohrer"
)

is_skipped_repo() {
  local target="$1"
  local item
  for item in "${SKIP_REPOS[@]}"; do
    if [ "$item" = "$target" ]; then
      return 0
    fi
  done
  return 1
}

is_skipped_org() {
  local target="$1"
  local item
  for item in "${SKIP_ORGS[@]}"; do
    if [ "$item" = "$target" ]; then
      return 0
    fi
  done
  return 1
}

gh api --paginate user/repos --jq '.[] | "\(.owner.login)\t\(.full_name)\t\(.clone_url)"' | while IFS=$'\t' read -r owner repo url; do
  [ -z "$repo" ] && continue

  if is_skipped_org "$owner"; then
    echo "Überspringe Org: $repo (Org: $owner)"
    continue
  fi

  if is_skipped_repo "$repo"; then
    echo "Überspringe Repo: $repo"
    continue
  fi

  repo_dir="$TARGET_DIR/${repo}.git"
  mkdir -p "$(dirname "$repo_dir")"

  if [ -d "$repo_dir" ]; then
    echo "Aktualisiere: $repo"
    git -C "$repo_dir" remote update --prune
  else
    echo "Klone (Mirror): $repo"
    git clone --mirror "$url" "$repo_dir"
  fi
done
```

It is very important that you adjust the TARGET_DIR, for example with:
```bash
TARGET_DIR="/f/backup/2026_12-github_m-106"
# or TARGET_DIR="/c/Users/tobia/github-backup"`

# ...

# Skip specific repos
SKIP_REPOS=()

# Skip all repos from an organization
SKIP_ORGS=(
  "EpicGames"
)
``` 

Finally you can execute the bash to backup your repos:
```bash
TARGET_DIR="/f/backup/2026_12-github_username && bash backup-github.sh 2>&1 | tee "$TARGET_DIR/backup.log"
```





