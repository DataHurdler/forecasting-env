# Labs

One lab for each lecture that has one, as a Quarto (`.qmd`) file you can run. `Week00_basics.qmd` is the optional
page on regression and testing, for anyone who wants it before Lecture 2. The recording on Canvas
works through the same file, step by step.

Do the lab before its assignment. Each lab builds code that the assignment needs, so you start the
assignment with something that already runs. Labs are not graded, and you do not submit them.

## How to work on one

Copy the lab into a folder of your own first, so that `git pull` can still update the original:

```bash
mkdir -p my_labs
cp labs/Lecture01_lab.qmd my_labs/
```

If you downloaded the ZIP instead of cloning, make a `my_labs` folder next to `labs` and copy the file
in with your file manager.

Then open your copy, run it one cell at a time, and fill in the parts marked **your turn**. The lab
finds the data by itself as long as your copy stays inside this repository and you opened the whole
folder in your editor.

The lab pages on the course site and the recordings were made with different package versions from the
ones you installed. `QUARTO_GUIDE.md` lists both, under "The versions this course uses", and says which
labs print different numbers because of it.

Labs are corrected during the term. Run `git pull`, or download the week's file again from the link on
that week's Canvas page, before you start.
