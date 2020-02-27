# 5. Integrating the Toolkit

### 5.1. Conceptual Architecture Modules

The conceptual model in **Figure 5.1** is broken down into modules and sub modules that will
allow for expandability and allow for plug-in support for future desired formats.

![Page-32-Image-17](uploads/0012bab71e331f000f5b708a594e517e/Page-32-Image-17.png)  
**Figure 5.1: Toolkit Conceptual Architecture**

### 5.2. Apache Commons Chain

The Apache Commons Chain supports the Toolkit’s conceptual Architecture by providing an
API that facilitates the "Chain of Responsibility" design pattern. For more information see:
http://commons.apache.org/chain/

Each module in the Toolkit will be a "command" that has an execute() method. Each execute()
method is passed a "context" parameter that isolates the command implementations from the
environment. The Toolkit will utilize the "context" to manage the input required between
modules. These are the default input key-value pairs that will be required for the Toolkit.

**SCPM_FILE** - String that represents the location of the S1000D SCPM file.

**RESOURCE_PACKAGE** - String that represents the location of the resource package that contains
all the S1000D files referenced in the SCPM.

**XML_SOURCE** - The IMS Manifest file that is generated from the SCPM.

**CP_PACKAGE** - File that represents the directory that is being used to build the SCORM content
package.

**URN_MAP** – File that provides a way to map the URN values for the resources to the file names.

**PDF_OUTPUT_OPTION** - String that specifies if the output of PDF should be the instructor
PDF or the student PDF. Values are -student of –instructor

**OUTPUT_DIRECTORY** - String containing the output directory of the toolkit.

**MOBLIE_FILES_TO_DELETE** - An ArrayList containing the paths to the files that need to be
deleted after a successful run of the mobile output.

**XAPI_ENDPOINT** - A String that specifies the URL of your xAPI endpoint (optional).

**XAPI_AUTH** - A String that specifies the authorization credentials for your xAPI endpoint. The format is "username:password". (optional).

### 5.3. Controller

The Controller class is the initial start of the Toolkit where the parameters (SCMP, resource
package and desired output) are passed into. Based off of the desired output the controller
initialized the appropriate chain of commands. These chains are controlled in the chain-
config.xml file. This configuration is further explained in section 6.4, Modifying the Apache
Commons Configuration.

### 5.4. SCORM Chain

#### 5.4.1. S1000D Conversion Module

**Input:** SCPM_FILE (Version 4.1), RESOURCE_PACKAGE

**Output:** SCPM_FILE (Version 4.0)

**Description:** Converts S1000D 4.1 learning data into S1000D 4.0 learning data so that it can be
processed by the toolkit. If /scormContentPackage/content/scoEntry/scoEntryItem exist is a 4.1
SCPM the SCPM file will be converted to a 4.0 SCPM.

#### 5.4.2. Pre-Process Module

Input: SCPM_FILE, RESOURCE_PACKAGE

Output: XML_SOURCE (The IMS Manifest file but will not have all the necessary information
at this point to be SCORM conformant.)

Description: The preprocessing is where the mapping from SCPM to SCORM IMS Manifest
file begins (XSLT transform). The reason for using a content aggregation structure that is a

standard is important. It is so that the pre process can be easily swapped out to support other
inputs in the future without affecting the rest of the Toolkit.

The first step takes all of the data module files and media files (ICN) in the
RESOURCE_PACKAGE to create a URN Resource Map, see **Figure 5.4.1a.** Each ICN
referenced by a data module is identified and located based on the <!ENTITY> elements in that
data module. Another reason for the URN_MAP to be produced is so that the
"resource/dependency" elements in the XML_SOURCE can be built in a later module.

![Page-34-Image-18](uploads/0756fb459f15a4a41c47d65cc5138e4a/Page-34-Image-18.png)  
**Figure 5.4.1a: Resource URN Map**

The URN Resource Map is structured in this way:
<rawtext>
<urn name="URN:S1000D:DMC-S1000DBIKE-AAA-D00-00-00-00AA-932A-T-H30A">
<target type="figure">DMC-S1000DBIKE-AAA-D00-00-00-00AA-932A-T-A_001-00_en-us.xml</target> </urn>
</rawtext>


Next the SCPM_FILE is transformed with an XSLT file to create the XML_SOURCE, see **Figure 5.4.1b.**  

![Page-34-Image-19](uploads/f1d62c6152bcd23fb083ff35ad3a65ec/Page-34-Image-19.png)  
**Figure 5.4.1b: Transformation**

Then all of the files from the URN Resource Map are added to the XML_SOURCE as
"resource" elements. The output of the Pre-Process module is the Manifest file. **Figure 5.4.1c**
shows the mapping of elements in the final manifest file to source elements in the original
SCPM.

![Page-35-Image-20](uploads/b0b1674d175d93c1bf6b50f111e5febf/Page-35-Image-20.png)  
**Figure 5.4.1c: SCPM - IMSMANIFEST Mapping**

#### 5.4.3. SCO Builder

**Input:** XML_SOURCE, CP_PACKAGE

**Output:** HTML SCOs, updated XML_SOURCE

**Description:** This is where the launchable learning resources are created. The default output of
the Toolkit is HTML SCOs. The CP_PACKAGE is created during this module. The files from
the resource package are copied over to the CP_PACKAGE and placed in a directory named
"resources/s1000d". The Toolkit Viewer Application files (from Toolkit Local Files) are also
copied over to the "resources/s1000d" directory. The created HTML SCOs will be copied over to
the directory named "resources/scos.

The XML_SOURCE (IMS Manifest file) will be updated during this process. See **Figure 5.4.2:**
SCO Builder. The location of the HTML SCOs will be used as the "href" attributes on the
appropriate "resource" elements. The Viewer Application files will be added as a common asset
"resource" element and a "dependency" element referencing this common resource will be added
to all the "resource" elements that contain SCOs.

![Page-36-Image-21](uploads/3b629c738302120c5e7b79c81099d921/Page-36-Image-21.png)  
**Figure 5.4: SCO Builder**

#### 5.4.4. Post-Process Module

**Input:** XML_SOURCE, CP_PACKAGE

**Output:** SCORM content package

**Description:** The post process will copy the ADL Schemas, IEEE LOM Schemas and
XML_SOURCE to the CP_PACKAGE and finally zip the file up into a SCORM content
package. Any cleanup of the Toolkit can happen here as well. See **Figure 5.5:** Post Process.

![Page-37-Image-22](uploads/8b4a139fac556978517c663221e31196/Page-37-Image-22.png)  
**Figure 5.5: Post Process**


#### 5.4.5. Clean Up Module

**Input:** None

**Output:** None

**Description:** Resets the context object so that values that may cause errors in subsequent runs
will be removed. Any folders that may have been created by the modules of the Toolkit are also
deleted.

#### 5.4.6. Viewer Application

The Toolkit Viewer application is a rendering engine packaged with the toolkit SCORM output.
The viewer was developed to serve as a rendering engine for the S1000D Bike sample for
S1000D learning content. While it provides support for a broad range of S1000D data elements,
it is not intended to serve as a comprehensive rendering engine for the entire spectrum S1000D

data modules or data elements. It is provided only to serve as an example of how S1000D
learning content can be rendered for display in a Web browser.

The viewer is a Web browser-based rendering environment. It consists of a collection XML
Style sheet translation (XSLT) files along with other files necessary to provide content
navigation and other features required for presentation of the content in a Web browser such as
Internet Explorer. The viewer is required because the S1000D content is left in its original XML
form. The Toolkit adds XML processing instructions to the S1000D XML content files to enable
the viewer rendering operations.

The viewer application also supports a basic implementation of the ADL/SCORM runtime
environment (RTE). Viewer support for the RTE is extended to the SCO initialize and SCO
terminate API methods. The viewer navigational and SCORM API scripting are contained in the
navScript.js file.

Users are free to modify the viewer application transformations and application scripting under
the conditions of the Toolkit copyright.

### 5.5. Mobile Chain

The S1000D Conversion Module and Clean Up Module are run in the mobile chain

#### 5.5.1. Mobile Builder Module

**Input:** SCPM_FILE, RESOURCE_PACKAGE, OUTPUT_DIRECTORY

**Output:** Mobile Web Application

**Description:** The web application builder is where the mobile web application files are created.
The SCPM_FILE and all of the files in the RESOURCE_PACKAGE are transformed into
HTML files that are wrapped with the jQuery Mobile Framework.

1. The first step takes all of the data module files and media files (ICN) in the RESOURCE_PACKAGE to create a URN Resource Map. The URN Resource Map is used in the transformation of the data modules.
1. The SCPM_FILE is then transformed to the home HTML page (index.htm) using xsl/bridge/toolkit/commands/scpmStylesheet.mobile.xsl.
1. Each data module referenced by the SCPM_FILE is then transformed into individual HTML pages to provide the content using xsl/bridge/toolkit/commands/dmStylesheet.mobile.xsl. This XSLT file utilizes some of the XSLT files from the SCORM Viewer Application.
1. A list.js file is then generated to control the navigation between pages in the mobile web application.
1. Finally all of the jQuery Mobile files plus additional required CSS and JavaScript files are copied over to the mobile output directory.

### 5.6. PDF Chain

The S1000D Conversion Module and Clean Up Module are run in the PDF chain.

#### 5.6.1. PDF Builder Module

**Input:** SCPM_FILE, RESOURCE_PACKAGE, PDF_OUTPUT_OPTION, OUTPUT_DIRECTORY

**Output:** PDF file

**Description:** The PDF Builder Module is the command that creates the PDF output of the
toolkit. The SCPM_FILE and all of the files in the RESOURCE_PACKAGE are transformed
into the PDF file.