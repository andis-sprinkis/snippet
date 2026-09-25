```sh
#!/usr/bin/env sh
set -euf
NL="
"

text="cba
abc
bca
abc
abc
aaa"

sch="abc"

tmp="${NL}${NL}${text}${NL}${NL}"
tmp="${tmp##"${tmp%%"${NL}${sch}${NL}"*}"}"
tmp="${tmp##"$NL"}"
tmp="${tmp%%"$NL"*}"

echo "$tmp"
```

```
abc
```

---

```sh
#!/usr/bin/env sh
set -euf
IFS_="$IFS"
NL="
"

text="cba
abc
bca
abc
abc
aaa"

sch="abc"

IFS="$NL"
for line in $text; do
  IFS="$IFS_"

  case "$line" in
    "$sch")
      echo "$line"
      break
    ;;
  esac
done
IFS="$IFS_"
```

```
abc
```
