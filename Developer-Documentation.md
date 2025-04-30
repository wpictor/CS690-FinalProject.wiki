This document explains how to recreate this projects' development environment.

## SDKs and Tools
* Install .NET V8. Link can be found [here](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) 
* Install Git. Link can be found [here](https://git-scm.com/)

## Clone the repository on your local machine
* Run the following command to clone the repository
     * `git clone https://github.com/wpictor/CS690-FinalProject`

## Testing
* Change directory in the solution folder
     * `cd HobbyTrackerProject`
* Run the test command
     * `dotnet test`

## Running
* Change directory to the project directory and then run
     * `cd HobbyTrackerProject`
     * `cd HobbyTracker`
     * `dotnet run`

## Development
Please follow the steps to contribute to the project:
* Create a branch
* Make necessary changes
* Test locally
* Commit and push your branch
* Create a pull request

## Make a release
* Go inside the solution directory
     * Publish the file with `dotnet publish`
     * Copy and paste hobby-list.txt and any hobby specific text files into the publish folder
     * Zip the directory with `zip -r HobbyTrackerProject.zip *`
* Create a new release in Github with updated version level
