# Local Setup Process for FRC Programmers

Joseph Jackson

1. Create a personal GitHub account
 * <http://github.com/>

1. [OPTIONAL] Install the Mac or Windows GitHub client application:
 * <http://mac.github.com/>
 * <http://windows.github.com/>

1. Install Eclipse according to FRC directions
 * Follow these directions for installing Java, Eclipse, and the FRC plug-ins
	https://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java

1. Install extra GitHub support in Eclipse
 1. Help > Install New Software…
 1. In the "Work with:" pop-up, select "Luna - http://download.eclipse.org/releases/luna"
 1. In the filter text box, enter "github"
 1. That should reveal a single package. Check the box in front of:
    Eclipse GitHub integration with task focused interface
 1. Press Next a few times and then Finish to complete the installation
 1. When prompted, restart Eclipse to enable the new software

1. Set up Eclipse Perspectives
 1. In the upper right corner of Eclipse, find the buttons for the configured perspectives
 1. If you see "C/C++", right-click and Close the perspective
 1. Under the Window menu, choose Open Perspective, then Other...
 1. Choose Java
 1. Repeat the steps to open the Git perspective
 1. You should see the Java and Git buttons in the upper right corner now

1. Import the existing team projects from GitHub
 1. Start Eclipse if it's not already running
 1. From the File menu, choose Import...
 1. Open up the Git item using the disclosure triangle
 1. Select Projects from Git 
 1. Select GitHub as the source
 1. Click Next >
 1. Enter "2015season" into the search field and click Search
 1. Select this item from the list:
   GirlsOfSteelRobotics/2015season
 1. Click Next >
 1. Make sure the Master branch is checked
 1. Click Next >
 1. Leave the default settings
 1. Click Next >
 1. The "Working Directory" should be selected, showing "git/2015season" under your home directory
 1. Click Next >
 1. A list of projects appears. Make sure they're all selected.
 1. Click Finish

The above process created a "git" folder in your home directory, with a "2015season" folder under it. Each of the projects that were imported exist as a folder under the "2015season" folder.

## [OUT OF DATE] Enable access to Javadocs
1. Old docs: <http://wpilib.screenstepslive.com/s/3120/m/7885/l/94594-accessing-and-using-the-javadocs>
1. WPI now has an official location to host the JavaDocs: <http://first.wpi.edu/FRC/roborio/release/docs/java/>
1. Still need to clean up this section with specific instructions

# Fix any Build Path Errors

You might get a warning for each project saying that "the project cannot be built until build path errors are corrected." The specific error, shown further down, is that the "networktables" and "wpilib" classpath variables weren't set. Follow these steps to define them which will fix all the build errors.

1. Under the Eclipse or Windows menu, choose Preferences...
1. Open Java > Build Path > Classpath Variables
1. Click the New button
1. Enter "networktables" as the name
1. Click Folder... and navigate to this directory under your home directory:
   wpilib/java/current/lib
1. Click the New button
1. Enter "wpilib" as the name
1. Click Folder... and navigate to the same directory as above
1. Click OK to close the dialog
1. Eclipse will offer to rebuild all the projects with the new settings in place. Let it do so.

Another possible error is: 
`AnalogInput cannot be resolved to a type
Command cannot be resolved to a type`

1. Create a temporary FRC Java project to reset the environment and fix all projects
 1. From the File menu, choose New…
 1. In the submenu, choose Project (NOT Java Project!)
 1. Open WPILib Robot Java Development
 1. Select Example Robot Java Project
 1. Click Next >
 1. The Select Example Project to Create wizard opens
 1. Choose GearsBot, click Next >
 1. Enter the Project Name "temp"
 1. Click Finish
 1. All the errors should disappear after a minute
1. Now delete the "temp" project:
 1. Right-click on "temp" 
 1. Select Delete from the pop-up menu
 1. IMPORTANT: enable the "Delete project contents on disk" option to clean up the unneeded files
 1. Click OK

## Move this to a procedural document:

1. When you complete a set of changes and want to share them with the team:
 1. Switch to the Git perspective in the upper right of the Eclipse window
 1. Click on the Git Staging tab
 1. Drag the files that are related to your change from Unstaged to Staged area
 1. Enter a meaningful description in the Commit Message area
 1. Use "Commit and Push" to commit the changes locally and also send them up to GitHub
