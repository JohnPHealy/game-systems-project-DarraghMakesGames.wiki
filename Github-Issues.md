During this project, I have encountered issues when pulling this repo to a new machine. Assembly files for certain packages (Cinemachine, the new InputSystem, and ProGrids) would not compile when the project was opened on a new device. As such, any scripts referencing those packages were broken, as they could not recognise the appropriate namespaces.

After some trial and error, I discovered that some crucial files were not being transferred because of the standard Unity .gitignore. Deleting the .gitignore file, as well as the Unity project Library folder, allows the project to be pulled from the repo and opened successfully. I have implemented this as a workaround solution.

Below is a screenshot of the problem as it occurs when using the .gitignore file.

![](https://i.imgur.com/1dt8kob.png)