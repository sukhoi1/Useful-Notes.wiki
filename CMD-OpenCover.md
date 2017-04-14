### CMD OpenCover

**CMD Path With Spaces Should Wrapped Into ""**:
* For example: "C:\SOME PROJECT NAME\packages\OpenCover.4.6.519\tools\OpenCover.Console.exe"


**CMD input must be without spaces:**
* " -register:[space]user" is wrong;
* " -register:user" is correct;

**Useful:** TeamCity logs OpenCover cmd command;

### OpenCover parameters:

| Parameter | Source | Default Path |
| --------- |:-------------:| ----- |
| Open Cover | Install-Package OpenCover | ".\packages\OpenCover.4.6.519\tools\OpenCover.Console.exe" |
| NUnit     | Install-Package NUnit.Runners | ".\packages\NUnit.ConsoleRunner.3.6.1\tools\nunit3-console.exe"  |
| Output | - | c:\coverage\project.xml |
| Filter | +[ProjectName*] -[*Tests]* |     |
| Report Generator | Install-Package ReportGenerator | ".\packages\ReportGenerator.2.5.6\tools\ReportGenerator.exe" |

