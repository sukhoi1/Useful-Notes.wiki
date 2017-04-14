### CMD OpenCover

**CMD INPUT MUST BE WITHOUT SPACES:**
* " -register:[space]user" is wrong;
* " -register:user" is correct;

**Useful:** TeamCity logs OpenCover cmd command;

### OpenCover parameters:

| Parameter | Source | Default Path |
| --------- |:-------------:| -----:|
| OpenCover | Install-Package OpenCover | 600 |
| NUnit     | Install-Package NUnit.Runners |   2 |
| Output | c:\coverage\project.xml |     |
| Filter | +[ProjectName*] -[*Tests]* |     |
| ReportGenerator | https://www.nuget.org/packages/ReportGenerator/ |     |