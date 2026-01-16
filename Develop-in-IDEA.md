This document provides a guide on how to configure the development and debugging environment for the CUBRID Migration Toolkit(CMT) project using IntelliJ IDEA.

Since CMT is originally designed based on the Eclipse RCP(Rich Client Platform), you must use the **`cmt-idea-config-generator`** tool to generate IntelliJ-compatible configuration files and Run Configurations for a seamless experience in IntelliJ IDEA.

> ⚠️ Limitations
> * Currently, this tool supports running and debugging **only the CMT GUI (Eclipse RCP based)** application.
> * It **does not** support running or debugging the CMT Console version.
> * For full compatibility and a stable debugging environment for all features, we strongly recommend [using the Eclipse IDE](https://github.com/CUBRID/cubrid-migration/wiki/Develop-in-Eclipse).

## 1. Prerequisites
Before starting the configuration, please ensure the following requirements are met.

### 1.1 Required Software
Component | Recommended Version | Download
-- | -- | --
Eclipse IDE for RCP and RAP Developers | 2025.03 | https://www.eclipse.org/downloads/packages/release/2025-03/r
Java Development Kit (JDK) | 21 or higher | https://adoptium.net/temurin/releases/?os=any&arch=any&version=21
Apache Maven | 3.9 or higher | https://maven.apache.org/download.cgi

### 1.2 Pre-configuration in Eclipse
Before proceeding with IntelliJ configuration, you **must run CMT at least once in the Eclipse IDE** to establish the basic environment.
If you have not set up the Eclipse environment yet, please refer to the [Develop in Eclipse](https://github.com/CUBRID/cubrid-migration/wiki/Develop-in-Eclipse) first.

## 2. Project Directory Structure
For a smooth configuration, it is recommended to place all relevant repositories under the **same root directory** (e.g., a `CMT` folder).
```text
CMT/
├── cubrid-migration/          # Main CMT source code
├── cmt-idea-config-generator/ # Config generator source code
└── cubrid-migration-idea/     # Generated project configuration for IntelliJ
```
### Checkout Source Code (Clone)
```shell
# 1. Create a root directory for the workspace
mkdir -p CMT
cd CMT

# 2. Clone the main CMT source code
git clone https://github.com/CUBRID/cubrid-migration.git

# 3. Clone the configuration generator tool
git clone https://github.com/Srltas/cmt-idea-config-generator.git
```

## 3. Generate IntelliJ Configuration Files
This step analyzes the Eclipse project structure and generates modules and configuration files for IntelliJ IDEA.

1. Navigate to the `cmt-idea-config-generator` directory.
2. Execute the script appropriate for your operating system.

You must specify the Eclipse plugins folder path using the **`-e` option**.

**Mac/Linux(Bash):**
```shell
cd cmt-idea-config-generator

# Run the generator
# -e: Path to the 'plugins' folder within your Eclipse installation
./runGenerator.sh -e /path/to/eclipse/plugins
```

**Windows (CMT/PowerShell):**
```cmd
cd cmt-idea-config-generator

:: Run runGenerator.bat
runGenerator.bat -e "C:\path\to\eclipse\plugins"
```

## 4. Open Project in IntelliJ IDEA
Once the configuration generation is complete, launch IntelliJ IDEA to load the project.

1. Open IntelliJ IDEA and click **File > Open**.
2. Select the generated project folder located under the workspace root (e.g., CMT/cubrid-migration-idea).
> Note: You must open the **generated folder** (`cubrid-migration-idea`), not the original source folder (`cubrid-migration`), for the IntelliJ-specific settings and Run Configurations to load correctly.
3. Once opened, IDEA will automatically index the modules and dependencies.

### 4.1 Project SDK Setup
After opening the project, you need to explicitly specify the Java version.

1. Go to **File > Project Structure...** (`Cmd + ;` or `Ctrl + Alt + Shift + S`).
2. Navigate to the **Project** tab.
3. Set the **SDK** to **21 (version 21)**.
4. Ensure the **Language level** is set to **21 - Sealed types, pattern matching for switch...**, then save.

## 5. Run and Debug
The configuration tool has automatically generated the necessary **Run Configuration**.

1. Click the Run Configuration selector in the top-right toolbar of IntelliJ IDEA.
2. Select **`CMT Desktop`**.
> **Note for macOS Users**<br>
> If you are running on macOS, you must add the `-XstartOnFirstThread` flag to the **VM options**.<br>
> * **Configuration Step:** Open "Edit Configurations..." from the selector menu and add the flag to the **VM options** field.
3. Click the **Run (▶)** or **Debug (🐞)** button to start.

Once the CMT application launches successfully, you can utilize the powerful features of IntelliJ IDEA for development and debugging.