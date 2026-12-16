# Updating an IP allow list with Python

This [Google Cybersecurity coursework exercise](https://github.com/md-irfanhossain/google-cybersecurity-certificate-portfolio) reads IP addresses from a text file, removes selected entries and writes the remaining addresses back to the same file. The script demonstrates local file handling. It does not change network or firewall settings.

[Read the Python script](allow.py) · [View the original coursework copy](https://github.com/md-irfanhossain/google-cybersecurity-certificate-portfolio/blob/main/update-allow-list.py)

## Run the example

You need Python 3 and a local copy of this repository. The sample file `allow_list.txt` is missing from the repository. The commands below create a temporary folder and a disposable input file so your own lists stay untouched.

From the directory containing `allow.py`, run this in a macOS or Linux terminal.

```sh
demo_dir=$(mktemp -d) &&
cp allow.py "$demo_dir/" &&
(
  cd "$demo_dir" || exit 1
  printf '%s\n' 192.0.2.10 192.168.25.60 192.0.2.20 192.168.203.198 > allow_list.txt
  python3 allow.py
)
```

### Expected output

```text
192.0.2.10
192.0.2.20
```

Two addresses in the example match the removal list. The third address on that list, `192.168.140.81`, is absent, so the script skips it. The two remaining entries keep their original order.

## How it works

1. `update_file()` reads the file and splits the text on whitespace.
2. For each address in the removal list, it checks for a match and removes the first occurrence.
3. It joins the remaining entries with line breaks and overwrites the input file. The script then prints the updated contents.

## Limitations

- The filename and removal list are hardcoded. A missing or unreadable file raises an error.
- Duplicate entries can remain because each removal uses `list.remove()` once.
- The script treats each token as text and does not validate IP addresses or create a backup. Use disposable data for this exercise.
