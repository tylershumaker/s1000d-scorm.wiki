# Introduction

### 1.1.About this document

This documentation covers conceptual, usage, integration and troubleshooting information needed to operate the S1000D Transformation Toolkit, an open source tool that converts S1000D 4.0, 4.1, and 4.2 data into a SCORM 2004 3rd Edition content package, a SCORM 2004 4th Edition content package, a mobile web application, or Portable Document Format (PDF). The Toolkit is one deliverable from "The Bridge Project". The Bridge Project’s objective is to reduce data ownership costs and increase production efficiencies by integrating technical data and training content production in a common source database (CSDB). The Office of the Under Secretary of Defense for Acquisition, Technology and Logistics (OUSD(AT&L)) funded the project from its Reduction in Total Ownership Cost (RTOC) program. Advanced Distributed Learning (ADL) Initiative, Office of the Secretary of Defense for Personnel and Readiness (OSD(P&R)) managed the Bridge Project.

**NOTE:** Subsequent references to the Toolkit in this document mean the S1000D Transformation Toolkit. Subsequent references to SCORM mean SCORM 2004 3rd Edition. Subsequent references to S1000D include both 4.0 and 4.1 releases.


### 1.2. The Bridge Project Motivation

The goal to educate and train in rapidly changing technical environments requires information products of many types to be efficiently updated by and distributed to the right people at the right time and in the right format. To reach this goal, organizational practices that have historically delayed training content production until after products and systems are deployed must share common business processes and infrastructure, such as data acquisition, production, management and delivery. Sharing business practices and infrastructure is now possible with the release of the S1000D Technical Data Specification, Issue 4.0. The release provides a data strategy that allows learning data to be expressed in a neutral way that directly ties content to products, components, and doctrines. S1000D is an ideal part of a data readiness solution because:

* S1000D has been widely adopted across programs and countries.
* S1000D uses XML, the very nature of which is neutral, non-proprietary and portable.
* S1000D supports data interchange between programs and vendors.
* S1000D ties each item of data to a system component via a Standard Numbering System
         (SNS), a set of unique configuration codes.

Currently developers create and maintain technical and training content in applications and databases that are not integrated. This lack of integration negatively affects life cycle costs and readiness in these ways:

* Training development timelines can be long due to developmental and operational system testing schedules. Technical data and training content are both dependent on system testing finalization. Direct and timely data reuse and re-purposing before, during and after testing is prevented by unintegrated authoring environments.
* Training content is not traceable to authoritative technical content. Thus a lag time exists between the time engineering change specifications are received and training content is identified and updated.
* Training content is often needlessly duplicated due to a lack of authoritative source and system traceability.
* The costs of development and update of training are not factored into life cycle costs due to lack of standard processes tied to authoritative technical content.

The Bridge Project will provide a collection of tools that will "bridge" the technical data and learning content domains using S1000D as shared data specification. The Bridge tools will:

* Provide an ability to integrate any learning content authoring tool with any authoritative source database.
* Provide an ability to rapidly adjust learning content in response to changing system requirements.
* Optimize the development process for content reuse.
* Facilitate the integration of technical learning content into life cycle support.
* Transform S1000D learning and technical data modules into a SCORM content package,
mobile web application and PDF formats.

### 1.3. S1000D Transformation Toolkit

The Toolkit is an open source framework and a reference implementation supporting the transformation, packaging and viewing of S1000D data into SCORM content package, mobile web application and PDF formats. The functionality offers a consistent method for systems- based training developers to create technical learning content using traceable S1000D asset formats grouped into learning modules and transform the assets and grouped learning modules into one of these formats.

### 1.4. S1000D Transformation Toolkit Scope

#### 1.4.1. S1000D Support

The Toolkit supports content authored, published and maintained according to S1000D Releases 4.0 and 4.1. Current capability has focused on providing support for learning data modules and the SCORM Content Package Module (SCPM). The viewing stylesheets provided in the Toolkit were designed specifically to transform the Descriptive and Procedural DMs provided in the Bike Sample data. Implementers can extend the framework to allow full support of any data module type by providing their own stylesheets. Additionally, the Toolkit support only covers the transformation of the organizing schemas. New features of the 4.1 Learning Data Modules are not yet supported.

Schemas that are out of scope of this Toolkit release include:

* Crew/Operator
* Fault
* Parts Data
* Maintenance Schedule
* Process Module
* Container
* Wiring Data
* BREX
* Technical Information Repository
* Checklists

**NOTE:** For the SCORM output, the Toolkit does not provide a comprehensive S1000D content viewer. The viewer application provided with the Toolkit is designed to specifically to support the S1000D markup found in the S1000D Bike Learning Sample. If output content processed by the Toolkit does not render as expected, it may be necessary to customize the viewer rendering transformation files to achieve the desired rendering results.

#### 1.4.2. SCORM Support and Limitations

Only support for SCORM 2004 3rd Edition content package conformant output is provided. The Toolkit provides the ability to produce two different ways to render the assessments in the SCORM content package. One option handles the assessments with Flash templates and the other option transforms the assessments to HTML/JavaScript formats.

The current Toolkit release does not transform S1000D sequencing and navigation features into the SCORM content package. If sequencing and navigation behaviors are applied to the SCORM output, they will not be present in subsequent transformed versions of the same content. These open source features may be added as needed by toolkit users and supported in future releases of the toolkit.

#### 1.4.3. Mobile Web Application Support and Limitations

The mobile web application output is based on the JQuery Mobile Framework 1.0 Beta 3. Currently the mobile web application output is available in two different versions, performance support output and course output. The performance support output is intended to be used in the field to get information while executing a task, so no assessments are included. Data modules with a learnEventCode of "E" will not be included this output. The mobile course output includes all of the learning data modules and technical data modules referred to by the SCPM.

References to ICN files in the data modules that are Flash files (.swf) are included in the mobile web application output. However, not all mobile devices (e.g., Apple products) support Flash so these files will not render on all devices.

See also:
* http://jquerymobile.com/
* http://jquerymobile.com/gbs/ (contains list of devices supported by JQuery Mobile)

#### 1.4.4. PDF Support and Limitations

The PDF outputs are produced using the Flying Saucer open source project. Two output formats for PDFs are supported. The first output format is a student format that contains the text and graphic content. The other output format for the PDF is an instructor format. The only difference between the instructor version and the student version is that the instructor version contains the answers for the assessments. Flash files in the data modules are not supported in the PDF file. Also active user interfaces such as drop-downs are not supported.

See also:
* http://code.google.com/p/flying-saucer/ 

### 1.5.About S1000D

S1000D is an international specification for the procurement and production of technical publications. It is an SGML/XML standard for preparing, managing, and exchanging equipment maintenance and operations information. It was initially developed by the AeroSpace and Defence Industries Association of Europe (ASD) for use with military aircraft. The standard has since been modified for use with land, sea, and commercial equipment. S1000D is copyrighted by the S1000D Council, which includes board members from ASD, the United States' Aerospace Industries Association (AIA), and the Air Transport Association (ATA). It is maintained by the S1000D steering committee, which includes national industry and defense representatives from most of the countries currently using the standard.

See also:
* http://www.S1000D.org 

### 1.6.About SCORM

The Sharable Content Object Reference Model (SCORM®) integrates a set of related technical standards, specifications, and guidelines designed to meet SCORM’s high-level requirements— accessible, interoperable, durable, and reusable content and systems. SCORM content can be delivered to your learners via any SCORM-compliant Learning Management System (LMS) using the same version of SCORM.

See also:
* http://www.adlnet.gov/Technologies/scorm
* http://www.adlnet.gov/Technologies/scorm/SCORMSDocuments/Previous%20Versions/index.aspx

### 1.7.About Mobile Web Applications

A mobile web application can be hosted on any web server and accessed through a device’s web browser. This Toolkit produces the mobile web application to run across platforms and devices using open web technologies like HTML, CSS and JavaScript. It uses the JQuery Mobile framework to provide a UI that is similar to native application UIs and provides touch interactions such as swiping, tapping, pinching and rotating.

See also:

* http://www.w3.org/TR/mwabp/
* http://www.w3.org/2011/02/mobile-web-app-state.html

### 1.8.About PDF

Portable Document Format (PDF) is an open standard for document exchange. 

See also:

* http://www.adobe.com/content/dam/Adobe/en/devnet/acrobat/pdfs/PDF32000_2008.pdf 

### 1.9.Toolkit Users

The primary Toolkit implementer and user communities will be CSDB vendors, LMS vendors, content development tool vendors and application developers. The CSDB vendors can integrate the Toolkit into their CSDB application to produce the SCORM content package, mobile web application and PDF formats. LMS vendors can integrate the Toolkit into their applications to fetch and import S1000D training content from a CSDB. Content development tool vendors can incorporate the Toolkit for developmental and testing purposes. Independent vendors will be able to create applications that fetch content from any CSDB and create the SCORM content package, mobile web application and PDF formats.

### 1.10. Licensing
The Toolkit is licensed for use, at the user's election, under the GNU Lesser General Public License, under the Eclipse Public License v 1.0 or the Apache Software Foundation License v2.0.

If, at the time of use, the Project Management Committee, consisting of the Source Forge project team members, has designated another version of these licenses or another license as being applicable to the Toolkit, user may select to have its subsequent use of the Toolkit governed by such other designated license.

A copy of the GNU Lesser General Public License -v 1.0 is available at
http://opensource.org/licenses/LGPL-3.0

A copy of the Eclipse Public License v 1.0 is available at http://opensource.org/licenses/eclipse- 1.0.php

A copy of the Apache Software Foundation License 2.0 is available at
http://opensource.org/licenses/apache2.0.php

**The following statement must be included in any copies of Toolkit code:**

The S1000D Transformation Toolkit is licensed for use, at the user's election, under the GNU Lesser General Public License, under the Eclipse Public License -v 1.0 or the Apache Software Foundation License v2.0. If, at the time of use, the Project Management Committee has designated another version of these licenses or another license as being applicable to the S1000D Transformation Toolkit, user may select to have its subsequent use of the S1000D Transformation Toolkit governed by such other designated license.

A copy of the GNU Lesser General Public License -v 1.0 is available at
http://opensource.org/licenses/LGPL-3.0

A copy of the Eclipse Public License -v 1.0 is available at
http://opensource.org/licenses/eclipse-1.0.php

A copy of the Apache Software Foundation License 2.0 is available at
http://opensource.org/licenses/apache2.0.php