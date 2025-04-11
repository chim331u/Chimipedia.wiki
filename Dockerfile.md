# Understanding Dockerfile

[Dockerfile sample](https://gist.githubusercontent.com/aliyildizoz/826d8057969d0ba91cb5e10f7d9b8d49/raw/bb6556683547c93e5abe1f827a0adf19b20fb24f/Dockerfile)

![image](https://github.com/user-attachments/assets/8df092d8-2f00-4f5d-8a35-5d9de0829d6a)


`FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base`

We pulled an image with the **FROM** instruction and gave it a temporary name (**base** in this case).  

`USER app`

Switch to an **app** user: after this instruction, our OS changes the default user(root) to the app user. The app user has fewer permissions than the root user, which is better than using a limitless permission user for potential security vulnerabilities. 

`WORKDIR /app`

With this instruction, we switched to the /app directory. If /app doesn’t exist, Docker creates it. This directory contains our published application files: 

_base-stage_

_└── app_

`EXPOSE 8080`

`EXPOSE 8081`

Specify to docker that our app uses the 8080 and 8081 ports. **This is not a port publish**; Our application uses these ports between other containers that connect to it, **not outside the container**. If you want to access the ports from outside the container, you should make a port publish.

`FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build`

We can use multi-stage builds in Dockerfiles. In this Dockerfile, we have 4 stages; every stage has a name and some operations to prepare the final stage. We use it to build multiple operations simultaneously, reducing the building time and the image size.
In this line, we create a stage called build from .Net SDK Image. In this stage, we perform our application’s build operations.

`ARG BUILD_CONFIGURATION=Release`

In this line, we declared an ARG called BUILD_CONFIGURATION with default value(Release). We will use this arg to change the build and publish configuration when we build Dockerfile.
We can use an arg like this ARG VERSION then, if we add the arg with $ in our base image statement like this FROM base-image:$VERSION we can change the version when building the Dockerfile with --build-arg flag.

Example: `docker build --build-arg VERSION=1.0 -t my-app:1.0`

`WORKDIR /src`

We switch to the /src directory in the build stage. Every stage has its own file system based on the image of the stage. So this is the directory, and the /app directory in the 3. line are in the different file systems.

![image](https://github.com/user-attachments/assets/f0733ddc-72bd-4b29-bbff-2b4931ee16da)

`COPY ["DockerDemoWebApi/DockerDemoWebApi.csproj", "DockerDemoWebApi/"]`

In this line, we copy our app file with the .csproj extension to the DockerDemoWebApi directory in the /src file. When we use the COPY instruction, Docker creates a directory even if it doesn't exist in the image.

![image](https://github.com/user-attachments/assets/e6546c30-bc01-4f0b-95ba-3e7b189611b0)

The important thing about the COPY instruction is to consider which path to use when executing the docker build command. If we provide the wrong build context to the command, Docker does not find the files we want to copy and give an error.

`RUN dotnet restore "./DockerDemoWebApi/DockerDemoWebApi.csproj"`

We use RUN instructions to execute specified commands. In this line, we execute the dotnet restore command. This command creates config files to install our packages for the provided project. (./DockerDemoWebApi/DockerDemoWebApi.csproj).

![image](https://github.com/user-attachments/assets/6d757ab1-7ba9-4fc5-817f-6272ef7ccf3d)

`COPY . .`

We copy everything **from the build context to the src directory** in this line.

![image](https://github.com/user-attachments/assets/5f11c6ff-c902-4473-a83a-e9e4956e2308)

`WORKDIR "/src/DockerDemoWebApi"`

We changed the working directory to build our application.

`RUN dotnet build "./DockerDemoWebApi.csproj" -c $BUILD_CONFIGURATION -o /app/build`

Build our application with dotnet build command. To build our application with this command, we should give the application path where the files with the .csproj or .sln extension exist. With -c flag, we indicate which configuration(Debug or Release) we build the application with. We used $BUILD_CONFIGURATION arg here. This means we can provide this value when we build Dockerfile. If we don't provide it, the Docker uses the default arg value(8th Line). With -o flag, we provide the path that dotnet saves the created files after the building process.

![image](https://github.com/user-attachments/assets/3a41ff39-5fd0-45cd-9ba2-0797847a756e)

`FROM build AS publish`

Create a stage from another stage like here(16th line). In this stage, we do our publishing operations.

`ARG BUILD_CONFIGURATION=Release`

You may ask why we defined the BUILD_CONFIGURATION arg again; can’t we use the previous one? I quote from the docker doc. for the answer.

`RUN dotnet publish "./DockerDemoWebApi.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false`

Publish the app using the provided configuration. The only strange thing is **/p:UseAppHost=false .** This expression means set false value to the UseAppHost property (/p:). Basically, the UseAppHost property controls whether or not a native executable(the .exe file) is created for deployment. In the container, we don't execute this file manually;

![image](https://github.com/user-attachments/assets/735a4ff4-2837-4fee-bc4d-50526022823b)

`FROM base AS final`

Create a stage named the final from the base stage.

`WORKDIR /app`

We change the working directory to /app.

`COPY --from=publish /app/publish .`

In the COPY instruction, we can also copy files from another stage or an image from a registry. To use COPY like that, we use --from flag. In this line, we copied all the files in the publish folder from the publish stage to the /app directory:

![image](https://github.com/user-attachments/assets/6a62c9a0-f32f-4146-8498-e6959cd9dfdb)

`ENTRYPOINT ["dotnet", "DockerDemoWebApi.dll"]`

After making our application ready to run, we use ENTRYPOINT instructions for the running operation. Here, we tell Docker to run our application automatically when someone creates a container from the image created from this Dockerfile.

**TODO: WASM APPLICATION and NGINX**

