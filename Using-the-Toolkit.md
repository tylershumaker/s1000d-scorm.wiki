# 4. Using the Toolkit

### 4.1. The Input Package

The Toolkit requires two inputs:

* The SCPM: The SCPM is an XML file that is an output of S1000D. For the Bike
demonstration project it is found in the directory, examples/bike_SCPM.
* The Resource Package directory: This directory contains the data module resource XML
files referenced by the SCPM. For the Bike demonstration project it is the
examples/bike_resource_package directory.

### 4.2. Toolkit Local Files Needed for SCORM

The Toolkit contains two directories that are used to produce a SCORM content package:
ViewerApplication and xsd.

#### 4.2.1. Viewer Application

**Figure 4.2.1** shows all the files required to render the data modules in the browser and to do the
SCORM API communication at runtime. Examples include APIWrapper.js, s1000d_4.xslt,
navScript.js and SCO header images.

![Page-26-Image-13](uploads/ba4f4f8036be3636c99c12d347c82593/Page-26-Image-13.png)  
**Figure 4.2.1**: Viewer Application Files

#### 4.2.2. XSD

**Figure 4.2.2** shows all of the IEEE Learning Object Metadata (LOM) schemas files, the ADL
SCORM schema files and IMS content package schema version IMS CP 1.1.4 (ADL and IMS
schemas are highlighted).

![Page-27-Image-14](uploads/96abf130990b687712e159922252e15c/Page-27-Image-14.png)  
**Figure 4.2.2: Schema Files**

### 4.3. Toolkit Local Files Needed for Mobile Web Application

The Toolkit contains one directory that is required for the mobile web application output,
mobiApp.

#### 4.3.1. mobiApp

**Figure 4.3.1** shows all the files required to transform the SCPM and Data Modules into the
mobile web application output.

![Page-28-Image-15](uploads/57740d93ec04e2953e95cc129d5a1739/Page-28-Image-15.png)  
**Figure 4.3.1: Mobile Web Application Files**

### 4.4. Running the Toolkit, Command Line SCORM Transformation....................................................

The Toolkit is also implemented into an application using command line interface. These are the
instructions for running the Toolkit from the command line:

1. Click Start > Run from the toolbar.
1. Type cmd in the Open field.
1. Change the command prompt to the Toolkit location, e.g., c:\s1000DToolkit1.0.
1. Submit the command for SCORM, mobile web application or PDF, as provided in the following subsections.

Confirmation messages will be displayed when the Toolkit processing completes successfully.
#### 4.4.1. SCORM Command

Here is the command syntax for the SCORM output:  

java –jar Toolkit.jar “<scpm_location>” “<resource_package_directory>” <–scormflash | –scormhtml> “<output_directory>”

or  

java –jar Toolkit.jar "<scpm_location>" "<resource_package_directory>" <–scormflash | –scormhtml> "<output_directory>" "<xAPI_endpoint_URL>" "<xAPI_Username:xAPI_Password>"

**SCORM examples:**

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC-S1000DBIKE- 06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" – scormflash

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC-S1000DBIKE- 06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" – scormhtml "C:\myFolder"

**xAPI examples (use only if configuring an xAPI endpoint) :**

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC-S1000DBIKE- 06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" – scormhtml "C:\myFolder" "https://lrs.org/xapi/" "user:password"

#### 4.4.2. Mobile Web Application Command

Here is the command syntax for the mobile web application output: 

java –jar Toolkit.jar “<scpm location>” “<resource package directory>” <–mobileperformancesupport | - mobilecourse> “<output directory>”

**Mobile web application examples:**

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC-S1000DBIKE- 06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" – mobileperformancesupport

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC-S1000DBIKE- 06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" – mobilecourse "C:\myFolder"

#### 4.4.3. PDF Command

Here is the command syntax for PDF output: 

java –jar Toolkit.jar “<scpm location>” “resource package directory”> <–pdfstudent | -pdfinstructor> “<output directory>”

**PDF examples:**

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC-S1000DBIKE- 06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" - pdfstudent

java -jar Toolkit.jar "C:\s1000DToolkit1.0\examples\bike_SCPM\SMC- S1000DBIKE-06RT9-00001-00.xml" "C:\s1000DToolkit1.0\examples\bike_resource_package" –pdfinstructor "C:\myFolder"

#### 4.4.4. Toolkit Successful Completion

When the Toolkit processing completes successfully, the confirmation messages displayed
depends on the output selected.

For SCORM:

* Executing S1000D Converter
* Conversion of SCPM 4.1 to SCPM 4.0 was successful
* Executing PreProcess
* Conversion of SCPM to IMS Manifest was successful
* Executing SCOBuilder
* SCOBuilder processing was successful
* Executing Post Process
* Content Package creation was successful
* Executing Clean Up
* Clean Up Complete

For mobile web application:

* Executing S1000D Converter
* Conversion of SCPM 4.1 to SCPM 4.0 was successful
* Executing Mobile Builder
* MobileBuilder processing was successful
* Executing Clean Up
* Clean Up Complete

For PDF:

* Executing S1000D Converter
* Conversion of SCPM 4.1 to SCPM 4.0 was successful
* Executing PDF Builder
* Successfully created PDF
* Executing Clean Up
* Clean Up Complete

### 4.5. SCORM Transformation

The Toolkit’s SCORM transformation process converts the content aggregation structure defined
in the SCPM to the aggregation structure of a SCORM IMS Manifest file. All titles, metadata
and referenced files from the SCPM are mapped to specific XML structures that define the IMS
Manifest file.

The Toolkit locates the SCPM and resource folder by way of the user provided URL parameters.
The SCPM and resource folder URLs provide the locations of all the files needed to transform
the S1000D managed content referenced in the SCPM to a SCORM content package. The
Toolkit locates and gathers the content files into the folder structures referenced within the IMS
Manifest. The content is also grouped within the IMS Manifest into SCO organizations to reflect
the collection of SCOs defined in the SCPM.

The Toolkit transformation process also provides a Viewer Application (viewer) for the output
SCORM content package. The viewer is a browser-based rendering environment. It consists of a
collection XML style sheet translation (XSLT) files along with other files necessary to provide
content navigation and other features required for presentation of the content in a Web browser
such as Internet Explorer. The viewer is required because the S1000D content is left in its
original XML form. The Toolkit adds XML processing instructions to the S1000D XML content
files to enable the viewer rendering operations.

The generated SCO files, all of the Viewer Application files and all of the necessary SCORM
schema files are then added as references in the imsmanifest.xml structures to complete the
transformation. The imsmanifest.xml file and all of the required resources (S1000D data

modules, S1000D ICN files, SCO files, Viewer Application files and the SCORM schemas) are
then packaged into a .zip file to produce the output SCORM content package.

NOTE: Currently the Toolkit does not perform validation on the content package. If there is a
reference to a missing data module or ICN file in the SCPM or any of the referenced data
modules then the imsmanifest.xml file produced by the Toolkit could result in SCORM content
package validation errors.

### 4.6. Reviewing the SCORM Output Package

The Toolkit consumes the inputs, processes the transformation procedures and produces a
SCORM content package. It is placed inside the "s1000DToolkit1.0" directory. The name of the
content package will be:

* <value of the scormContentPackageTitle element from the SCPM with _ replacing any
whitespaces>.zip
* Example: S1000D_BIKE_Learning_Sample.zip

NOTE: If the provided Toolkit GUI is used to run the Toolkit then the confirmation messages or
error messages will be saved in the directory "s1000DToolkit1.0/logs" to files named toolkit-
.log. This feature is not currently available when the Toolkit.jar file is used to run
the Toolkit.

When the Bike sample course is uploaded to a SCORM Conformant LMS and run, it will display
the Bike course. **Figure 4.5**  is a screenshot of one of the content screens.

![Page-31-Image-16](uploads/85d2c1f6ec246ce2c71e21fe62f2cf6e/Page-31-Image-16.png)  
**Figure 4.5: Bike Sample Course**
