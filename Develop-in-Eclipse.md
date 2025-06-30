> Even if this is your first encounter with **Cubrid Migration Toolkit(CMT)**, simply following this guide will take you all the way from cloning the repo -> building -> running & debugging in on sitting. Everything below assumes **Eclipse IDE 2025-03**.

## Table of Contents

## Prerequisites

Component | Recommended Version | Install / Verify
-- | -- | --
Eclipse IDE for RCP and RAP Developers | 2025‑03 | Download from https://www.eclipse.org/downloads/packages/release/2025-03/r
Java Development Kit (JDK) | 21 | Check with java -version. Install from https://adoptium.net/temurin/releases/?os=any&arch=any&version=21
Apache Maven | ≥ 3.9 | Verify with mvn ‑v
Git | ≥ 2.40 | Verify with git --version

> CMT relies on proprietary **CUBRID Eclipse plug-ins** that are **not** on the Eclipse Marketplace. You must install them manually via a P2 update site.

## Clone the Source
Open a terminal, cd into your workspace directory and run:
```
# 1) Clone the offical repo
git clone https://github.com/CUBRID/cubrid-migration.git

# 2) Enter the repo
cd cubrid-migration

# 3) First build: downloads a lot of Maven artifacts, so be patient
./build.sh   # macOS / Linux
./build.ps1  # Windows PowerShell
```

## Install the CUBRID Eclipse Plug-ins
1. In Eclipse opne **`Help ▸ Install New Software…`**
2. Paste the following URL into the **Work with** field and hit Enter:
```
https://ftp.cubrid.org/CUBRID_Tools/Dev/p2-site/
```
3. Once the bundles load, **Select All -> Next**
4. Walk through the wizard -> Finish
5. Click **Restart Now** when prompted.

> After restart you can check installation via **About Eclipse ▸ Installation Details** - search for `cubrid`.

## Import the Project
1. **`File ▸ Import...`**
2. Choose **`Maven ▸ Existing Maven Project`**
3. Set Root Directory to the cloned `cubrid-migration` folder -> Finish
4. Wait untill the Progress view is quiet (the first dependency resolve can take several minutes).
5. If you still see red markers, run **`Project ▸ Maven ▸ Update Project...`**.
6. If Eclipse pops up Tycho Project Configurators install dialog, click **Cancel**.
  - If you've already installed it, proceed to "Did you install Tycho Project Configurators?" below.

## Run & Debug
#### Desktop Mode
Graphical Desktop Edition (RCP).
1. Toolbar 🐞 Debug ▼ -> **`Debug Configurations…`**
2. Right-click **`Eclipse Application`** -> New
3. Name: `desktop.product`
4. Program to Run: `com.cubrid.cubridmigration.product`
5. Plug-ins tab -> Add Required Plug-ins
6. Apply -> Debug

#### Console Mode
Command-line edition for scripted migrations.
1. **`Debug Configurations...`** -> **`Java Application`** -> New
2. Name: `console.product`
3. Project: `com.cubrid.cubridmigration.command`
4. Main class: click Search..., type `DoMigration`, select `DoMigration - com.cubrid.cubridmigration.command`
5. Arguments tab -> Program arguments, e.g.
```
start C:/migration_script.xml
```
6. Apply -> Debug

## Did you install Tycho Project Configurators?
when M2E detects plug-in projects it suggests installing **Tycho Project Configurators**. **Do not** install them - CMT ships its own Tycho setup and extra configurators will clash.

#### Remove Tycho Configuratiors (recommended)
1. **`Help ▸ About Eclipse ▸ Installation Details`**
2. Select Tycho Project Configurators -> Uninstall... -> restart Eclipse
3. After restart run **`Project ▸ Maven ▸ Update Project...`** to resync metadata.

#### Manual Lifecycle Mapping
1. **`Windows ▸ Preferences ▸ Maven ▸ Lifecycle mapping`**, press `Open workspace lifecycle mappings metadata`, then switch to the `Source` view.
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
