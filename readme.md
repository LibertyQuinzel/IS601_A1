
Creating a linux and git cheat sheet! 

pwd: displays the full path of the current directory that you are in.

ls: displays a list of all the files and directories in the directory that you are in.
Has 3 options
-l a detailed list 
-a includes the hidden files
-h human readable format files

mkdir: mkdir 'name_of_the_directory' creates a new direcotry in the directory that you are in.

cd: cd 'path/of/directory/without/quotes' goes to the directory that you mentioned. another way of saying it is, the current directory changes to the path you specified.

rm: rm filename :will delete the file. 
Has 2 options
-r will delete a directory
-f deletes without confirmation.

cat: cat filename : will dsiplay the contents of the file.

whoami: displays the name of the current user aka username.

lscpu: displays information about your machine's cpu.

echo: echo "string!" :will display the message inside quotes, or display the value of a variable. for e.g. echo DATA will display the value of the variable DATA.

cp: cp sourcefile destination :will copy the contents of the file from the source to the destination. the destination can be a file name or a path to a directory. if you wish to copy directories, use the -r option.

git init: initializes a new git repository in the current directory. 

git add: git add filename : add a specific file to the staging area, that is, you're making changes before committing them

git commit:git commit: Records the changes that git add command added. -m option for adding a message in "quotes".  

git rm: git rm filename : similar to git add, you can remove files before committing.
 
git checkout: git checkout existingbranch, git checkout -b new-branch : switches between branches, or creates new branches, respectively.
