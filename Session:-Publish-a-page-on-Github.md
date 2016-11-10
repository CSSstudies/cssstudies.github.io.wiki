# How to publish a website on Github
Walk-through: http://pages.github.com/       

If necessary, create a Github account. Otherwise, sign in.         
If you sign up for the first time, Github asks if you want to start a project. You don't ;). (Projects are a new shiny feature of Github and they want to promote it.)        

## 1. Create a new repo
Follow the steps on http://pages.github.com/.        
You want to create a user site.     
  
## 2. The question "What git client are you using?" was answered with: A terminal.
### 2a. This requires git (a versioning control system)      
https://en.wikipedia.org/wiki/Git       

### 2b. Download and install git
https://git-scm.com/download/       
(Note for Windows: During installation, the installer asks many questions. Simply use the default options.)

## 3. The terminal (aka console)
On Mac: Open the terminal. (In the Spotlight Search, type in: Terminal)       
On Windows: Open the console. (Via the Start taskbar, it might also be called Prompt or Command Prompt.)      

### 3a. Now what the …%$@…?!!?
Here's a nice video for the first steps in the command line (that's another word for terminal or console).      
https://www.youtube.com/watch?v=-Vl4rpZVA6I      
Note: Some commands on Windows are a bit different.      

### 3b. Basic commands
#### Show (list) the content of the current directory (folder)      
Mac: `ls`      
Win: `dir`     
_When you open the terminal/console, it always starts at the home directory._      

#### Change the current directory (= when you click on a folder in your Finder/Explorer)      
_Imagine your folders and subfolders are visualized as a tree. If you open a folder, you go one level down. If you go back, you go one level up._      
Both: `cd <name-of-folder>`      
(= you go one or more level down.)     
Both `cd ..`     
(= you go one level up)           
Example: `cd css-exercises`        
(Note: The pointy arrows are not used, this is a convention to show "put your own name in here".)       

#### Create a new directory     
Both: `mkdir <name-of-folder>`     

## 4. Clone your repository
Head back to https://pages.github.com/ and follow the steps 2-5.      
**On step 2:** Before you clone, you might want to create a specific folder the exercises. In the terminal, `cd` your way to that folder.           
**On step 3:** You can also go to your Finder/Explorer and copy an existing file (or create new file or add whatever you want).      
**On step 4:** If you get an error and the terminal/console says something about missing or untracked files, run `git init` once. "Run xyz" means: Type in the command and hit enter. The computer then actually runs the command ;). `git init` initializes and starts tracking all changes inside your directory.     


