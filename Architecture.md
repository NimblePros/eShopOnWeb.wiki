The main application in the eShopOnWeb solution is a monolithic ASP.NET Core web app. It is organized according to Clean Architecture principles, such that dependencies on infrastructure concerns are minimized throughout the application. Business concepts and domain model concerns are kept in the ApplicationCore project, which other projects depend on.

Learn more about Clean Architecture with ASP.NET Core 6 in this dotNetCONF video:

[![image](https://github.com/user-attachments/assets/1c05c20a-47a9-4c68-9118-3f0c5ad505a6)](https://www.youtube.com/watch?v=lkmvnjypENw&ab_channel=dotNET)
