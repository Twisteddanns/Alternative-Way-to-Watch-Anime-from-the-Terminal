# Alternative Way to Watch Anime from the Terminal (locally)

This goes without saying, there is nothing preventing you from watching Anime normally by using a File Explorer. However, using **fzf** and some additional tools, you can improve your Terminal navigating experience, especially through a CLI script that streamlines everything even further.

Important to note that this guide is oriented towards Linux users, though similar steps can be taken on other Operating Systems.

Also, initially this just a simple shell script that was relevant for a YouTube video I made, but since then, I decided to build an executable because I thought it would cooler. Tho I did use **Gemini Antigravity** for helping me build the executable.

## Prerequisites

Before running the tool, make sure you have a dedicated folder where your local Anime episodes (`.mp4` / `.mkv`) are stored—either on an internal drive or on external storage. You no longer need to hardcode this path into the script manually (yeh, that used to be a thing before I updated this)

Required packages:
* `mpv`
* `fzf`
* `grep`

Optional packages (hmmm, zenity or kdialog might be kinda required, but eh):
* `mediainfo` (for rich media metadata previews inside `fzf`; falls back to basic file details if unavailable)
* `zenity` or `kdialog` (opens your desktop's native folder-picker window to select your Anime folder; falls back to terminal input with tab-completion if neither is installed)

## Installation

**Step 1: Clone the repository and make `weeb` executable**

```bash
git clone https://github.com/Twisteddanns/Alternative-Way-to-Watch-Anime-from-the-Terminal.git
cd Alternative-Way-to-Watch-Anime-from-the-Terminal
chmod +x ./weeb
```

**Step 2 (Optional): Install as a system-wide CLI command**

To run `weeb` from anywhere in your terminal without `./`:

```bash
mkdir -p ~/.local/bin
cp ./weeb ~/.local/bin/weeb
```

*(Make sure `~/.local/bin` is in your `PATH`, or install globally with `sudo cp ./weeb /usr/local/bin/weeb`.)*

## Usage

Run the script:

```bash
./weeb
# or simply:
weeb
```

### First-Time Setup & Changing Your Library Folder
* **First launch:** `weeb` automatically opens a native folder-selection pop-up window so you can choose your Anime library folder. Your selection is saved atomically to `~/.config/weeb/library` (or `$XDG_CONFIG_HOME/weeb/library`).
* **Interruption-safe:** If you cancel or close the pop-up on first launch, nothing is written and `weeb` will prompt you again on the next run. If an external drive is unplugged later, `weeb` detects the missing folder and prompts you to select a valid location.

### CLI Options

```text
Usage: weeb [OPTIONS]

Options:
  -s, --set-library [DIR]  Select or set the Anime library folder (opens a GUI
                           folder picker if DIR is omitted)
  -p, --print-library      Print the currently saved Anime library path
  -h, --help               Show this help message and exit
```

## Inspiration
[Ani-cli](https://github.com/pystardust/ani-cli): Definitely the tool that made me consider if you can achieve the efficiency wonders that ani-cli provides. This tool allows you to stream Anime from the terminal by scraping other Anime streaming websites.
