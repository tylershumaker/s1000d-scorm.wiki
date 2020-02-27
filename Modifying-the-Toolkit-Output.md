# 6. Modifying the Toolkit Output

The toolkit is open source and can be modified to publish variants of the output formats. This
section provides instructions for the most common modifications. After making changes, you
will need to create new jar files for the Toolkit. Then you will republish the output using the new
jar files you created.

### 6.1. Modifying the SCORM Output

The content package contains many graphics that serve as interface elements. These include
header, footer and navigation graphics. The process to modify one of these graphics so that an
output course is published with a different look is very easy.

You need to know which graphic(s) you need to change. **Figure 6.1** shows the interface elements
for the header and footer in the output course. The following table provides their filenames and
purpose.

![Page-40-Image-23](uploads/e992a0978418715e34d671e0b0edd1ca/Page-40-Image-23.png)  
**Fig. 6.1: Interface Elements**

Key | Graphic Name | Graphic Description
---|---|---
1 | toolkit_header_01.jpg | Bridge Project Header
2 | toolkit_header_02.jpg | Header Background, stretches horizontally
3 | toolkit_footer_01.jpg | Footer, left
4 | toolkit_footer_02.jpg | Footer Background, stretches horizontally
5 | toolkit_footer_03.jpg | Footer, middle
6 | toolkit_footer_04.jpg | Back Button
7 | toolkit_footer_05.jpg | Next Button
8 | toolkit_footer_06.jpg | Footer Background

To replace these graphics with new ones, use this procedure:

1. Navigate to s1000DToolkit1.0/ViewerApplication/app/images and fetch the images you wish to replace.
1. Using these graphics as a template for content and size, create new graphics for your interface using your organization’s logo, name, colors, etc.
1. Replace the existing graphics with the new ones in the app/images folder. The replacement graphics must have the exact same filename and type as the original.
1. Rebuild the JARs and republish the course using the procedure in section 6.5, Rebuilding JARs and Republishing Course.

#### 6.1.1. Changing Interface Elements with Different Filename or Type

You may need to replace one type of graphic for another. For example, the original may be a .jpg
and you may want to replace it with a .gif. If this is the case, you will need to modify html files
located at s1000DToolkit1.0/ViewerApplication/app. The header images are referenced in the
topz.htm file and the footer images are referenced in the navPage.htm file.

#### 6.1.2. Modifying the Course Stylesheet

You may need to modify the stylesheet that governs the look and feel of the course. The name of
this stylesheet is common.css which is found in "s1000DToolkit1.0\ViewerApplication\app."

#### 6.1.3. Modifying Viewer Transformations

To modify the way Data Modules are rendered to XML, you will need to modify the viewer
XSLT stylesheets. The viewer XSLT stylesheets are located in the "TrainingContent/app"
directory. The root XSLT stylesheet, used to transform Data Modules to HTML at runtime, is the
s1000d_4.xslt file. The subordinate stylesheets are linked in the root stylesheet through use of
"xsl:include" statements. The subordinate stylesheets are referentially named to indicate their
functionality within the rendering scheme.

### 6.2. Modifying the Mobile Web Application Output

The mobile web application utilizes the jQuery Mobile Framework. This framework provides
many ways to easily customize the themes, colors, styles and icons used. More information can
be found at http://jquerymobile.com/.

### 6.3. Modifying the PDF Output

The PDF module uses the Flying Saucer project. CSS files are used to transform the S1000D
XML to PDF. The CSS file can be found in the "s1000DToolkit1.0\cssPDF" directory. Styling
changes to the PDF output can be made to these CSS files. More information can be found at
http://code.google.com/p/flying-saucer/.

### 6.4. Modifying the Apache Commons Configuration

You may need to modify the Controller class, which is the initial start of the Toolkit. Currently
the toolkit has two different Controller classes: one for the command prompt (Controller.java)
and one for the JavaGUI (ControllerJFrame.java).

You may need to manipulate the chain. The chain is configured in chain-config.xml which is
found in "s1000DToolkit1.0\conf\bridge\toolkit."

See also: http://commons.apache.org/chain/cookbook.html

### 6.5. Rebuilding JARs and Republishing

After any modification is made, you will need to build new Toolkit jars and republish the output.
For rebuilding and republishing, follow these steps:

1. Access the Command Prompt. It is easily accessed from the toolbar by clicking Start > Run. In the Open field type cmd and hit Enter.
1. Change the command prompt to the location of the toolkit. For example: c:\s1000DToolkit1.0
1. To build the command line jar, type "ant" and press Enter. To build the gui jar, type "ant guibuild" and press Enter.

Once the build is complete rerun the toolkit and publish the output. The changes will be evident
in the published output.