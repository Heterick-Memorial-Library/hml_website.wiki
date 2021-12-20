# Introduction
While GitHub allows users to "push" changes and updates made in code files in their repository to their website, there is currently no way to connect this repository with our website in LibGuides. As such, it's important to follow a proper workflow that will ensure that files shared here are up to date, and that they are then added to the website. Below is a breakdown of the workflow for our how to migrate any changes to code here to our website, along with explanations of where certain code is located on the backend of the website.

## General Workflow
Code generated for the website should be shared here so that others can see which is the most up-to-date file. Unfortunately, the website has difficulty discerning files that share the same name, even if the file itself has been changed and re-uploaded. It's best practice to download a file from here, make changes, and then Save As under a different name before adding it to the website and then replacing the respective file in GitHub. For example, if you wanted to update the CSS file called CSS_A, you would need to upload it under the name CSS_B before removing CSS_A.

Code on the library website can be located in the following locations:
* Look & Feel (LibGuides, LibCal, and LibAnswers)
* Groups (LibGuides)

Full code files can be uploaded and added to our website under LibGuides>Admin>Look & Feel>Custom JS/CSS>Upload Customization Files. It is here that you'll add any updated CSS or JS files and add them to the appropriate field via their Include Code/URL.

Additionally, it's very important to check to make sure that any changes you make to a code file will properly display on the website. To do that, be sure to first add any new files to the Website Test group in LibGuides before placing it on the website proper. Please note, you can only test code using LibGuides. Any code meant specifically for LibCal or LibAnswers will need to be tested there during a period when less users are accessing those pages.

## LibGuides Workflow
LibGuides supports the bulk of the library website's pages (even excluding Research Guides), and as such, much of the code originates here. The code for the website, including files used on LibCal and LibAnswer, are under Admin>Look & Feel on LibGuides. This is also the section of the website where you'll be able to edit and change the code as needed.

### Header / Footer / Tabs / Boxes
The first tab of the Admin>Look & Feel page features fields which can be used to edit the header and footer for the website, as well as the favicon (the icon that appears in a browser tab next to the webpage name) and the fields to edit the boxes and side-nav tabs used throughout LibGuides.

HTML code for the header and footer is saved here on GitHub. As there is no way to upload HTML code files to LibGuides in the same way as CSS and JS, you'll need to copy/paste the code directly into their respective fields. Once you've done so, be sure to save the HTML in the field on LibGuides and make sure the appropriate file is updated here.

The file for the favicon is located in Image Manager, under Shared Library>Heterick Website. The HTML to pull the icon is simply `<link rel="icon" href="URL" />`, with URL being replaced by the link for the file.

The tabs and boxes fields are currently set to match the website design. The fields here impact the entirety of LibGuides, although individual users can set their own parameters for the boxes and tabs on their respective Research Guides. As such, it's important to make sure that the options chosen here do not negatively impact user experience and accessibility. Be sure to check color and font contrasts before making any changes.

### Custom JS/CSS
This tab houses the field used to enter any CSS or JavaScript code that will be reflected on LibGuides, as well as where the full files for that code may be stored. As mentioned previously, any updated code files that are added here must be renamed before being added. To add a file to the JS/CSS field, simply copy/paste the Include Code/URL located next to each file name. Be sure to update any files that are changed here in GitHub as well.

In addition to using code files to create the web design, you can also add code directly to the previously mentioned field. Due to how the system reads code, there may be times when it's useful to apply a short-term fix by adding code to the field, rather than to the code file. However, this should only be considered a temporary solution, and the cause of the error should be located and addressed in the appropriate file.

### Page Layout>Guide
In order to create a new webpage for the website, a template was created that features the necessary layout code. This template is titled "Heterick Library Webpage Template", and it can be edited under the Page Layout>Guide tab.

### Admin>Groups
In order to maintain the current set up of the website, multiple groups have been created to house specific pages. Important groups to note are:
* Research Guides
* Test Group
* Website Test Group

The design of these pages can all be altered using the pencil icon next to each group name. Under this page, you'll find tabs similar to those located under Admin>Look & Feel. Further information on each of these groups can be found on the [Website Groups wiki page](https://github.com/Heterick-Memorial-Library/hml_website/wiki/Website-Groups).

## LibCal Workflow
Similar to LibGuides, much of the code currently used for LibCal is located under Admin>Look & Feel. While code files can't be hosted here, you can still add the Include Code/URL link for the files from LibGuides to add them to the appropriate field. As a note, it is recommended against using code that is heavily specific to LibGuides in LibCal, as it can have adverse effect on LibCal pages. However, as much of the CSS and JS is general, this issue is mostly avoided. Additionally, it's important to remember to update the header and/or footer HTML here if any changes are made to it in LibGuides or LibAnswers. 

The only major difference for LibCal as compared to LibGuides when it comes to webpage development is the Hours Page Editor tab under Look & Feel. This editor is for the page used to host the University Libraries hours, and operates somewhat similar to creating a LibGuide page, though with less bells and whistles. When accessing the editor for the Hours page, you'll note that CSS is removed from the page, so it'll appear a bit wonky on the backend.

## LibAnswers Workflow
Code to alter the look of LibAnswers is located under Admin>System Settings>Look & Feel. As with LibCal, the fields to change the overall CSS/JS used on LibAnswers pages, and the HTML fields for the header and footer are located here. While the code files for the website cannot be hosted in LibAnswers, the Include Code/URL for the files in LibGuides can be added to the appropriate fields.

Similar to LibCal, it is recommended against using code that is heavily specific to LibGuides in LibCal, as it can have adverse effect on LibAnswers pages. For general code that can be shared across LibAnswers, LibCal, and LibGuides, it's important to make sure that this code is updated should any changes be made to one, such as the header and/or footer.