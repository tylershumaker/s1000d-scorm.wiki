# 3. Getting Started

### 3.1. System Requirements

The Toolkit is written in Java and requires Java SE 8 or newer (JRE) to be installed to execute the
application and the Java code.

### 3.2. Setup and Installation

The Toolkit package comes with all required tools except the Java JDK and the binary
distribution of Apache Ant.

#### 3.2.1. Toolkit Distributions

The Toolkit is currently available in a full source distribution format.

The full source distribution contains the source and executable code for the Toolkit plus all of the
documentation describing how to use the Toolkit. This distribution will allow you to modify
Toolkit Java code and look at how the Toolkit works.

The distribution is available for download from https://sourceforge.net/projects/s1000d-scorm/

#### 3.2.2. Installation

To install the full package:

* Download the full package from https://sourceforge.net/projects/s1000d-scorm/
* Unzip the package into the C:\ directory on Windows, or into a home directory on Linux.

Note: You cannot run a Toolkit build until you have installed the Java JDK and Apache Ant.

#### 3.2.3. Installing the Java JDK

You should always ensure that previous versions of Java and Ant are uninstalled before installing
new ones.

Installing the JDK on Windows:

To obtain the latest version of the Oracle JDK, enter the URL
http://www.oracle.com/technetwork/java/javase/downloads/index.html

1. Locate the "Download JDK" button to download the latest version. (The Toolkit was built using Java SE 8 or 11).  
2. Select the appropriate platform and language for your system. (Accept the License Agreements and complete all necessary forms on the site)  
3. Save and install the .exe file.   
4. Set the JAVA_HOME environment variable to location where you installed JDK.  
5. Add the bin directory to your PATH environment variable.  

To obtain the latest version of Open JDK, enter the URL and follow the download instructions
https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/downloads-list.html

For more details on setting environment variables, reference this section: Setting Environment
Variables on Windows.

#### 3.2.4. Installing the Apache Ant

You should always ensure that previous versions of Java and Ant are uninstalled before installing
new ones.

Installing Ant on Windows:

1. To obtain the latest version of Apache Ant, enter the URL:
    http://ant.apache.org/bindownload.cgi.
2. On the Apache Ant Project page, find the heading, Current Release of Ant.
3. Select apache-ant-1.8.2-bin.zip. Note that if you need to download encrypted versions, there are other links: PGP, SHA1, SHA512 and MD5.
4. Click Save to save it to your C:\ directory. Unzip it to be in the root of C, for example:
    C:\apache-ant-1.8.2. As a second check, ensure there is a bin directory within the ant directory: C:\apache-ant-1.8.2\bin.
5.Set the ANT_HOME environment variable to location where you saved Ant. Ex. C:apache-ant-1.8.2.
6. Add the bin directory to your PATH environment variable.

For more details on setting environment variables, reference this section: Setting Environment
Variables on Windows.

#### 3.2.5. Setting Environment Variables on Windows

The installation steps for Java and Ant require the setting of home and path variables. Start by
accessing the Environment Variables form:  

1. From the Start Menu, select Start > Settings > Control Panel.
2. Double-click System to open the System Properties window.
3. On the Advanced tab, click the Environment Variables button.

For the Java and Ant Home environment variables:  

1. Inspect the System Variables table for JAVA_HOME.
2. If the JAVA_HOME variable already exists, then edit it. Otherwise create a new variable called JAVA_HOME.
3. Set the variable to the location where you installed Java. For example: C:\ProgramFiles\Java\jdk1.6.0_21.
4. Inspect the System Variables table for ANT_HOME.
5. If the ANT_HOME variable already exists, then edit it. Otherwise create a new variable called ANT_HOME.
6. Set the variable to the location where you saved Ant. For example: C:\apache-ant-1.8.2.

For the PATH environment variable:

1. If the Path variable already exists, then edit it. Otherwise create a new variable called Path.
2. Add this text to the Path variable: %ANT_HOME%\bin;%JAVA_HOME%\bin. Note that all paths must be separated by a semicolon.

#### 3.2.6. Contents of the Toolkit

**Figure 3.2.6** shows the directories and files of the Toolkit. The table following describes each
directory.

![Page-18-Image-5](uploads/59a4284ac675fcd8dc1cdee4682205e0/Page-18-Image-5.png)  
**Figure 3.2.6: Toolkit Directories and Files**

Directory Description

root The root directory contains the Ant build.xml file, license files such as
APACHE-LICENSE-2.0.html, ECLIPSE-PUBLIC_LICENSE-1_0.html
and license.txt. The executable jar files Toolkit.jar (command line
executable) and ToolkitGUI.jar (Java GUI executable).

This GUI was implemented to give the developer a feel for the
functionality of the Toolkit and is not designed to be integrated within a
vendor application.

**Directory** | **Description**
---|---
conf | The conf directory contains the Apache Commons Chain Catalog XML document.
doc | The doc directory contains the JavaDoc files.
examples | The example directory contains the S1000D example bike data. Examples exist for both 4.0 and 4.1 bike data. The bike_resource_package directory contains the data module resource XML files for the Bike demonstration project. It also contains all image files referenced by the resource XML files. The bike_SCPM directory contains the S1000D SCPM for the Bike demonstration project.
lib | The lib directory contains libraries required by the executable. The directory includes jars for the Apache Commons Chain. It also includes jars for parsing, manipulating and outputting XML.
logs | The logs directory contains output logs for Toolkit executions.
mobiApp | The mobiApp directory contains CSS and JavaScript files needed for the mobile web application output.
pdfCSS | The pdfCSS directory contains the CSS files needed for the PDF output.
mobile | The mobile directory contains the mobile web application output content created by the Toolkit.
resources | The resources directory contains miscellaneous resource file.
src | The src directory contains the Java source code.
ViewerApplication | The ViewerApplication directory contains the .xslt, .css and other files needed to render the S1000D data modules in a browser.
xsd | The xsd directory contains the ADL and LOM XML Schema files.
xsl | The xsl directory contains the stylesheet that converts the SCPM to an imsmanifest.xml file.

### 3.3. Try the Toolkit

A Toolkit sample is provided to convert SCPM and resource files for the Bike sample project
into the SCORM content package, mobile web application or PDF format. A GUI interface is
provided to demonstrate this functionality. This is not meant to be used in a production
environment. Here are the steps to run the GUI and create the desired output.

**Step 1:** Locate the jar file, ToolkitGUI.jar, in the Toolkit download. Double-click the
ToolkitGUI.jar to reveal the GUI. For this example, the output selection is SCORM Content
Package. For other outputs, make a different selection. See **Figure 3.3a.**

![Page-20-Image-6](uploads/9ab9daf1dd5133cf154bcee15e0ae99d/Page-20-Image-6.png)  
**Figure 3.3a: Toolkit GUI**

**Step 2:** Click the browse button to search for the SCPM. Select the SCPM XML file and click
Open. **Figure 3.3b** shows the selected sample Bike project SCPM. This Toolkit download
contains a bike_SCPM directory for both S1000D Release 4.0 and 4.1.

![Page-21-Image-7](uploads/6fe81fcd3f85f2c165159443421b66d9/Page-21-Image-7.png)  
**Figure 3.3b: Toolkit Search for SCPM**

**Step 3:** After clicking the Open button, you will be returned to the Toolkit GUI, click the browse
button to search for the Resource Package. Select the Resource Package and click Open. **Figure
3.3c** shows the selected sample Bike project Resource Package. This Toolkit download contains
a bike_resource_package for both S1000D Release 4.0 and 4.1.

![Page-21-Image-8](uploads/4f17ef4611f4204f79d3792122551d87/Page-21-Image-8.png)  
**Figure 3.3c: Toolkit Search for Resource Package**

**Step 4:** After clicking the Open button, you will be returned to the Toolkit GUI, click the
browse button to search for the Output Directory. Select an output directory and click Open. The
output of the toolkit will be written to this directory.

**Step 5:** After the SCPM and Resource Package are selected, you will be returned to the Toolkit
GUI. Now click Run. The Toolkit will create the IMS Manifest and the content package. **Figure
3.3d** shows the results of the successful run.

![Page-22-Image-9](uploads/d065aa5abc5567bbd80ffbfa825df9a7/Page-22-Image-9.png)  
**Figure 3.3d: Toolkit Successful Run**

The Toolkit has now created a logs directory and selected output format. The SCORM output is
a SCORM zip file. For the Bike Project that will be S1000D_BIKE_Learning_Sample.zip. The
mobile web application output is in the mobile directory. These directories and files are found in
the Toolkit directory if no output directory is specified.

### 3.4. How Developers Will User the Toolkit

CSDB Vendors, LMS Vendors and Application Developers can use the Toolkit in three
scenarios:

* Publishing SCORM from an S1000D Compliant Application
* Importing S1000D Content into a Learning Management System
* Independent Application Development

#### 3.4.1. Publishing SCORM from an S1000D Compliant Application

In **Figure 3.4.1**, CSDB vendors produce S1000D applications that publish content that conforms
to the S1000D standard. CSDB developers will be able to integrate this Toolkit into their code so
that their product will be able to publish SCORM content package, mobile web application and
PDF outputs.

![Page-23-Image-10](uploads/9f43d45c46c4fb204575a2ac078f7a55/Page-23-Image-10.png)  
**Figure 3.4.1: Publishing from CSDB**

#### 3.4.2. Importing S1000D Content into a Learning Management System

In **Figure 3.4.2**, LMS vendors produce applications that courseware developers use to assemble
training content and publish in various formats, including SCORM, mobile web application and
PDF. LMS vendors will be able to integrate this Toolkit into their code so that their product will
be able to import S1000D content, and publish as one of those outputs. In this usage, training
developers will be able to import the S1000D content and share, duplicate or modify it to
conform to training design standards, before publishing it.

![Page-23-Image-11](uploads/949985729135bfe86539147a5174d10d/Page-23-Image-11.png)  
**Figure 3.4.2: Importing S1000D Content into a Learning Management System**

#### 3.4.3. Independent Application Development

In **Figure 3.4.3**, an independent application can be created that will take the SCPM and
associated resource package, from any S1000D application, as inputs, and output a SCORM
content package, mobile web application or PDF output. The SCORM content package can be

played on any Learning Management System that is certified to be conformant with the SCORM
standard. The mobile web application can up uploaded to any web server. The PDF can be
widely distributed.

![Page-24-Image-12](uploads/e6b1448a71c947a170f627f28c89af43/Page-24-Image-12.png)  
**Figure 3.4.3: Independent Application Development**
