## Cloning a new remote  Git reppository
git remote add origin https://github.com/sukhoi1/[repositoryName].git

git push -u origin master

## How to see an html page on github as a normal rendered html page to see preview in browser, without downloading?
http://stackoverflow.com/questions/8446218/how-to-see-an-html-page-on-github-as-a-normal-rendered-html-page-to-see-preview

## How can I have Github on my own server?
http://stackoverflow.com/questions/8390828/how-can-i-have-github-on-my-own-server
http://gitlabhq.com/


## Cloning an existing MVC lab-project with renaming Project-Folder (**important:** project name is supposed to be unique):
* Update solution name, solution folder name;
* Remove the project from solution in Visual Studio (without removing files);
* Open the folder in _Total Commander_ use "Find text" options to find all occurences (such as .gitignore, csproj, etc., but ignore user extension, obj/bin folder files);
* Open the files as tabs in _Notepad++_;
* Update all old project-name occurences to the new project-name;
* Add the project again to the solution.

*Related:* How do I rename a Project Folder from within Visual Studio? 
What makes the task more complicated is that there many project-name references in other files (which is an architectural issue of VS). http://stackoverflow.com/questions/211241/how-do-i-rename-a-project-folder-from-within-visual-studio

## Creating an initial MVC lab-project:
* empty MVC project;
* copy HomeController, Views/Shared folder, Content folder;
* update the app title in _Layout page;
* remove default scripts **(this breaks down mobile menu)** folder, otherwise GitHub will treat the project's language as JavaScript, not as C#;
* comment _Layout.cshtml scripts;
* check Site.css padding-top;
* PM> Install-Package Microsoft.CodeDom.Providers.DotNetCompilerPlatform (http://stackoverflow.com/a/31548221) if c# 6 is not supported.