# jj
A simple files search script where attached to .bashrc
![jj demo 1](images/jj1.png)
![jj demo 2](images/jj2.png)
![jj demo 3](images/jj3.png)

## Overview
Copy and paste this into the end of your .bashrc file to use it. With this tool, you can search for files by typing `jj “word”`; once you select the target file, you can jump directly to that directory. Additionally, in version 2, you can use `jj -d “word”` to delete all files matching the search results using `rm -rf`.

Note that fzf is required.

## Usage 
cd /home/user

copy and paste "jj.txt" or "jj_flesh_v.txt" contents to .bashrc

source .bashrc

## Features 
- simple
- fast
- only need copy and paste to .bashrc and source .bashrc

## Vision
Going forward, I want to make command operations more convenient by using a single command—starting with “jj”—in conjunction with arguments, to replace commands such as “cd,” “mv,” “rm,” “cp,” and “rsync.”

##  License

license is "[LICENSE](LICENSE)"
