# 2. Key Concepts

### 2.1. S1000D Transformation Toolkit Overview

Conceptually, the Toolkit is a black box that consumes S1000D input files and graphics from a
Common Source Database (CSDB) and produces a SCORM content package, mobile web
application or PDF output. The input files consist of a SCORM Content Package Module
(SCPM) and referenced S1000D data modules.

![Page-11-Image-2](uploads/f52b6d66e116a10b866ddd287e630a6d/Page-11-Image-2.png)  
**Figure 2.1: Conceptual Model of Toolkit Usage to Produce SCORM Content Package**

For SCORM, the Toolkit transforms the SCPM input file into a SCORM IMS Manifest and
creates SCOs from the S1000D data modules. These outputs are packaged into the SCORM
content package. Figure 2.1 illustrates SCORM transformations. For the mobile web application,
the Toolkit transforms the SCPM and referenced S1000D data modules into html files that can
be hosted as a mobile web application. Figure 2.2 illustrates mobile web application
transformations. PDF support will be delivered in a future release.

![Page-11-Image-3](uploads/78718088b77af1e34d61782e1e1c4834/Page-11-Image-3.png)  
**Figure 2.2: Conceptual Model of Toolkit Usage to Produce Mobile Web Output**

### 2.2. Toolkit Building Blocks

#### 2.2.1. Common Source Database (CSDB)

The CSDB is a collection of data modules documenting systems and components. According to
the S1000D specification, the CSDB is an information store and management tool for all objects
required to produce the technical publications and courseware within projects. The CSDB is the
source for the inputs to the Toolkit.

See also:

* http://www.s1000d.org

#### 2.2.2. SCORM Content Package Module (SCPM)

The SCORM Content Package Module (SCPM) is an aggregation file that references S1000D
data modules into authoritative course and SCO structures. The S1000D specification defines the
SCPM in Chapter 3.2 and Chapter 4.9.5.

The developer organizes the course in the SCPM by referencing S1000D data modules into
collections. Each collection is the basis for a SCO. The SCPM and the referenced data modules
are the inputs to the Toolkit.

See also:

* http://www.s1000d.org

#### 2.2.3. Data Module (DM)

Data Modules are configurable, reusable pieces of technical information stored in a CSDB. They
are uniquely identified by a Data Module Code (DMC). Each data module contains a metadata
section called the Identification and Status section. It identifies and describes the data module. A
separate Content section contains the technical content. The S1000D specification defines the
Data Module in Chapter 3.2.

The developer can organize the course in the SCPM by referencing data modules into the
collection.

See also:

* http://www.s1000d.org

#### 2.2.4. Input Package

The Toolkit input package contains the SCPM and referenced S1000D data modules sourced
from the CSDB. The input package represents the authoritative source to the output package. The
Toolkit output package is a SCORM content package, mobile web application or PDF.

#### 2.2.5. SCORM Output Package

This SCORM output package is a zip file containing the SCORM content package. The content
package contains an XML file called an IMS Manifest file, content called SCOs and any required
schemas. It can transport the training content to any Learning Management System that is
certified to be compatible with the SCORM standard. In the Learning Management System
environment, learners can launch and play each SCO, interact with its content and take
assessments. The Learning Management System can track overall user course and SCO statuses
and provide management reports.

To create the IMS Manifest, XSLT transforms the input package to the output package by
mapping the SCPM structures to IMS Manifest structures. To create the physical SCOs, the
Toolkit consumes the referenced S1000D data modules and creates them according to the
authoritative SCPM organization. Section 5 describes these transformation processes in more
detail.

**IMS Manifest**

The IMS Manifest is an XML document that describes the content structure and associated
resources of the SCORM content package. The IMS Manifest contains the transformed elements
of the SCPM in a format that an LMS can use.

The IMS Manifest and SCPM have similarities and differences and should be distinguished. The
SCPM is an S1000D document within the CSDB that identifies the S1000D data modules,
metadata and organizational structure that will be used in the various transformations. While
creation of the SCPM is a needed first step to repurpose technical content into SCORM
conformant content, it is not an object that a SCORM course can use or one that a Learning
Management System (LMS) can understand or process. The LMS requires the IMS Manifest to
describe all the metadata, organizations and resources of the SCORM course. It is agnostic of the
source of the content. The Toolkit bridges the two documents by transforming the authoritative
organizational data of the SCPM to the IMS Manifest data structure.

See also:

* http://www.adlnet.gov

**Sharable Content Object (SCO)**

The IMS Manifest within a SCORM content package references and organizes Shareable
Content Objects (SCOs) in the course. Each SCO is a collection of reusable assets. Each SCO is
physically represented by a single launchable learning resource. The SCO is the lowest level of
granularity tracked by a Learning Management System. A Learning Management System that
contains a SCORM conformant Run Time Environment can launch each SCO and communicate
with it through standardized protocols defined by SCORM.

When the Toolkit creates SCOs it uses the S1000D data modules referenced by the SCPM for
content. The launchable learning resource is an HTML frameset that is used to display the

navigation and content. For navigation, the frameset provides a list of the data module
documents. The order depends on the order in which they were originally listed in the SCPM.
For content, the data modules are transformed at runtime from data modules to HTML that is
viewed within the frameset. When the Toolkit-produced SCO is viewed in the browser, each data
module document is displayed as one screen.

See also:

* http://www.adlnet.gov

#### 2.2.6. Mobile Web Application Output Package

The Toolkit creates the web application output package according to the authoritative structure
of the SCPM. To create the mobile web application menu page, the Toolkit uses an XSLT to
transform the SCPM into a home HTML (index.htm) and then places it within an output
directory, as shown in **Figure 2.2.6.** The home HTML contains a menu. For each scoEntry
element in the SCPM, a clickable item is created in the menu. Since a scoEntry is a collection of
DMs, when a user clicks a menu item at runtime, the web application will display the content of
all the DMs, each in its own page, navigated sequentially. The order of DMs displayed to the
user is the order in which they are referenced in the SCPM.

To create each individual web application page, the Toolkit transforms each DM into an
individual HTML page and places each one into a directory associated with its parent scoEntry,
according to the SCPM. The naming convention for a transformed DM is: .htm. Each scoEntry is indexed with a number and can contain one or more DMs. For example, **Figure 2.2.6.** shows four transformed DMs placed within a scoEntry directory with an index of 17. The highlighted DM in the figure is:

17/ DMC-S1000DBIKE-AAA-D00- 00 - 00 - 00AA-100A-A-T2GC_0 01 - 00_EN-US.xml.htm

![Page-15-Image-4](uploads/b10a04a3e0bfcc001d2a03ab62c88cba/Page-15-Image-4.png)  
**Figure 2.2.6: Web Mobile Output**

The transformed menu page and data modules are wrapped in the JQuery Mobile "page"
structure that allows for the application of the Jquery Mobile Framework. The mobile web
application output package contains all of the generated HTML pages, all referenced S1000D
ICN files, the required Jquery Mobile JavaScript and CSS files, plus additional JavaScript and
CSS files need for navigation and formatting. This output package can then be hosted on any
web server or ported to a native mobile application with the use of various tools (ex. PhoneGap
or Appcelerator Titanium).

#### 2.2.7. PDF Output Package

The output of the PDF package is the PDF file containing the content of the S1000D course and
the assessments for the course. To view the PDF outputs use Adobe Acrobat to view the output.
Adobe Acrobat is available at http://get.adobe.com/reader/otherversions/