
# Alternative Way to Watch Anime from the Terminal (locally)

This goes without saying, there is nothing preventing you from watching Anime normally by using a File Explorer. However, using **fzf** and some additional tools, you can improve your Terminal navigating experience, especially through a shell script that can streamline the experience even further.

Important to note that this Guide is more oriented towards Linux users, but I'm sure there are similar steps you can take with other Operating Systems.





## Prerequisites:
The most important thing that you will need to set  up before anything is a dedicated folder for where you can store all of the Anime saved on your computer locally. This can be folder located either in your internal hard drive or on an external storage. Regardless, just make sure to save the directory path

In terms of which packages you need to have installed in order for the script the work, they are the following:
* mpv
* fzf
* grep
* mediainfo (mostly optional)

## Shell Script
**Step 1: Create the shell script file**

You can either create one using a text editor like nano or vim, or you can use a program like kate for a more graphical experience. The name can be something like “weeb.sh”

```sudo nano ./weeb.sh``` 

**Step 2: Writing the script**

It's important to note that you will need to replace where it say ```/path/to/``` with the actual directory path of the folder that has all of your Anime stored. 
You can copy the following script and paste it to weeb.sh:

```
#!/bin/bash

export LC_ALL=C

tput smcup

LIBRARY="/path/to/"
LAST_QUERY=""

# Create a temporary list to ensure sorting is consistent
LIST_FILE=$(mktemp)
find "$LIBRARY" -type f \( -iname "*.mp4" -o -iname "*.mkv" \) | sort -V > "$LIST_FILE"

trap 'tput rmcup; exit' EXIT

while true; do
    # 1. Open fzf with the 'suggested' next episode pre-filled
    RESULT=$(fzf --query "$LAST_QUERY" --print-query --height=95% --preview 'mediainfo {}' --preview-window down --border=double --pointer='→' --reverse --tiebreak=index < "$LIST_FILE")

    mapfile -t OUT <<< "$RESULT"
    TYPED_QUERY="${OUT[0]}"
    SELECTED_FILE="${OUT[1]}"

    # 2. If ESC is pressed, clean up and exit
    if [ -z "$SELECTED_FILE" ]; then
        rm "$LIST_FILE"
        break
    fi

    # 3. FIND THE NEXT EPISODE
    # We find the current file in our list and pick the one right after it (+1)
    NEXT_EP=$(grep -x -A 1 -F "$SELECTED_FILE" "$LIST_FILE" | tail -n 1)

    # 4. Update the query for the next loop
    # We use the filename (basename) so the search bar stays clean
    if [ "$NEXT_EP" != "$SELECTED_FILE" ]; then
        PARENT_DIR=$(basename "$(dirname "$NEXT_EP")")
        FILENAME=$(basename "$NEXT_EP")
        LAST_QUERY="$PARENT_DIR $FILENAME"
    else
        LAST_QUERY="$TYPED_QUERY" # If it's the last ep, keep what we typed
    fi

    # 5. Play
    mpv --save-position-on-quit "$SELECTED_FILE"
done
```

**Step 3: Make it an executable**

For this step, you will just simply need to use chmod to make the file executable.

```sudo pacman chmod +x ./weeb.sh```

## Inspiration
[Ani-cli](https://github.com/pystardust/ani-cli): Definitely the tool that made me consider if you can achieve the effeciency wonders that ani-cli provides. This tool allows you to stream Anime from the terminal by scraping other Anime streaming websites.
