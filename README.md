# Brighter-bits' Everybody Codes

My collection of python solutions to the Everybody Codes Quests. If you can't tell, I very much enjoy programming puzzles; but if they don't have whimsy then I'm not doing them (I'm looking at you Leetcode).

[Everybody Codes](https://everybody.codes/) is a website containing some programming puzzles (similar to Advent of Code). It's set inside a High Fantasy world, and calls each puzzle a Quest. Each Quest contains three parts, with different inputs for each part.

These quests are released periodically throughout the year in batches.
- Events are the main attraction containing twenty quests which are released throughout November.
- Stories are smaller batches of three quests which happen randomly throughout the year.
- GridOS tournaments also happen randomly, and are quests designed around a custom 2D turing-machine language (which I developed the [first extension for](https://github.com/Brighter-bits/ec-gridos-syntax-checker)). With how messy it can get, I haven't yet uploaded these, but I am thinking to do so in the future.
- Games are a new one which look quite interesting. Though with how they seem to focus less on programming, I may not upload these here.

Either way, I try to stay on top of every Event, Story, GridOS tournament and Game on the website. Hopefully I don't fall too far behind.

## Repository Structure

From the root of the repository, each collection of quests is given a folder. The `.gitignore` contains all files I don't want committed to the repository. Each folder is in the format: `[Year/Story Number] The Name of the Collection`.

Inside each folder are the Quests. Each Quest is formatted as `Quest{number}.py`, and running the Quest will output each of the three solutions (as long as the input is named correctly). Alongside the Quests are a README.md, which contains my thoughts and when I'm in a good mood a high-level overview of that day's solution.
