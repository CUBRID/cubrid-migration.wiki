New to developing the CUBRID Migration Toolkit(CMT) in Eclipse?  
This page walks you through the complete development setup, from cloning the repository to building, running, and debugging CMT in Eclipse, step by step.  
It is intended for developers who want to work with the CMT source code locally, and it assumes **Eclipse IDE 2025-03** as the development environment.

## Prerequisites

Component | Recommended Version | Download
-- | -- | --
Eclipse IDE for RCP and RAP Developers | 2025‑03 | https://www.eclipse.org/downloads/packages/release/2025-03/r
Java Development Kit (JDK) | 21 | https://adoptium.net/temurin/releases/?os=any&arch=any&version=21
Apache Maven | 3.9.x (3.10 or later is not supported) | https://maven.apache.org/download.cgi
Git | ≥ 2.40 | https://git-scm.com/downloads

## Clone the Source
Open a terminal, move to your workspace directory, and run:
```
# 1) Clone the offical repo
git clone https://github.com/CUBRID/cubrid-migration.git

# 2) Enter the repo
cd cubrid-migration

# 3) First build - downloads a lot of Maven artifacts, so be patient
./build.sh   # macOS / Linux
./build.ps1  # Windows PowerShell
```

## Install the CUBRID Eclipse Plug-ins
1. In Eclipse opne **Help ▸ Install New Software…**
2. Paste the following URL into the **Work with** field and press Enter:
```
https://ftp.cubrid.org/CUBRID_Tools/Dev/p2-site/
```
3. Once the plug-in list load, click **Select All ▸ Next**.
4. Complete the wizard and click **Finish**.
5. When prompted, restart Eclipse.

> Verify the installation via **Help ▸ About Eclipse IDE ▸ Installation Details** search for `cubrid`.

## Import the Project
1. **File ▸ Import...**
2. Select **Maven ▸ Existing Maven Projects**.
3. Set **Root Directory** to the cloned `cubrid-migration` folder and click **Finish**.
4. Wait until the Progress view is idle (the first dependency resolution may take several minutes).
5. If red error markers remain, run **Project ▸ Maven ▸ Update Project...**.
6. If Eclipse proposes installing **Tycho Project Configurators**, click **Cancel**.
> If you've already installed it, proceed to "Did you install Tycho Project Configurators?" below.

## Run & Debug
#### Desktop Mode (RCP)
1. Toolbar **Debug ▼ ▸ Debug Configurations…**
2. Right-click **Eclipse Application ▸ New**.
3. Name: `desktop.product`
4. Program to Run: `com.cubrid.cubridmigration.product`
5. On the **Plug-ins** tab click **Add Required Plug-ins**.
6. **Apply ▸ Debug**.

#### Console Mode (CLI)
1. **Debug Configurations... ▸ Java Application ▸ New**.
2. Name: `console.product`
3. Project: `com.cubrid.cubridmigration.command`
4. Main class: click **Search...**, type `DoMigration`, select `DoMigration - com.cubrid.cubridmigration.command`
5. **Arguments** tab ▸ **Program arguments**, e.g.
```
start C:/migration_script.xml
```
6. **Apply ▸ Debug**.

## Did you install Tycho Project Configurators?
whenever M2E detects plug-in-style projects it pops up a prompt to install **Tycho Project Configurators**. **Skip this prompt**. CMT already includes its own Tycho setup, and adding extra configurators will cause conflicts. If you have already installed them, choose one of the two fixes below.

#### Remove Tycho Configuratiors
1. **Help ▸ About Eclipse ▸ Installation Details**.
2. Select Tycho Project Configurators and click **Uninstall...**, then restart Eclipse.
3. After restart, run **Project ▸ Maven ▸ Update Project...** to resynchronise metadata.

#### Manual Lifecycle Mapping
1. **Windows ▸ Preferences ▸ Maven ▸ Lifecycle mapping** and click **Open workspace lifecycle mappings metadata**, then switch to the **Source** view.
2. Write the following configuration, save the file, and restart Eclipse.
```xml
<lifecycleMappingMetadata>
    <pluginExecutions>
        <pluginExecution>
            <pluginExecutionFilter>
                <groupId>org.eclipse.tycho</groupId>
                <artifactId>tycho-packaging-plugin</artifactId>
                <versionRange>[1.0.0,)</versionRange>
                <goals>
                    <goal>package-plugin</goal>
                    <goal>package-feature</goal>
                </goals>
            </pluginExecutionFilter>
            <action>
                <configurator>
                    <id>org.eclipse.m2e.pde.connector.configurator.tycho</id>
                </configurator>
            </action>
        </pluginExecution>
    </pluginExecutions>
    <lifecycleMappingFilters>
        <lifecycleMappingFilter>
            <symbolicName>org.eclipse.m2e.pde.connector</symbolicName>
            <versionRange>[2.1.2,)</versionRange>
            <packagingTypes>
                <packagingType>eclipse-plugin</packagingType>
                <packagingType>eclipse-feature</packagingType>
            </packagingTypes>
        </lifecycleMappingFilter>
    </lifecycleMappingFilters>
</lifecycleMappingMetadata>
```
