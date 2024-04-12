## Overview
This document outlines how to maintain the site for our project.

From the sample file:
>Think about someone (perhaps the client) who already knows WordPress taking over the running of the site itself: how do they add new content - as a page or a post? In what category? You may have used a plugin for a calendar of events or something, which needs to be described. Do not recreate WordPress documentation, but clearly explain to the client’s site maintainer how this particular site is organised and can be updated.

>[!NOTE]
>This document is a guide to maintaining the prototype site for U3A Online. 
>The document assumes the user has general knowledge of using WordPress for creating and editing posts and pages.
>- [WordPress Documentation Overview](https://wordpress.org/documentation/overview/)

## The Theme Customizer
> Section explaining the U3A Theme customizer options.

The theme customizer is part of WordPress, but the U3A Theme has additonal custom functionality inside the customizer. This section covers all of the fields in the customizer, what they change, and how to change them.

### At a Glance ( What is available for editing in the customizer? )
- Site Identity
	- The Logo displayed in the header
	- The tagline displayed in the header
	- The site icon (the icon in the browser tab)
- Homepage Control
	- Member call to action
	- Logged-in non-member call to action
	- Visitor call to action
- Colours
	- Background Colour
		- The background colour of pages on the site.
- Site Text
	- The information displayed in the header 
		- Phone number, email, etc.

### Site Identity

This customizer section is used for controlling the Logo, Tagline and Icon of the site. 

The logo is only displayed inside the header.
The tagline is also only displayed inside the header alongside the logo.
The icon is displayed on all pages in the browser tab.

### Homepage Control

This customizer section is entirely custom to the U3A Theme.
The section controls the "hero" section on the homepage. This section is what displays the image and text on that image on the homepage.

#### Visitor vs Non-member vs Member
An important discussion for this customizer section is what is a visitor, non-member and member as the homepage section displays different information to different users based on this criteria.

A visitor is:
- A user that is not logged in

A non-member is:
- A user that is logged in but not a paying member of U3A Online

A member is:
- A user that is a paying member of U3A Online

#### Homepage Control Options
- Call to Action Heading
	- This is the text for the large heading displayed over the image.
- Call to Action Text
	- This is the text displayed under the heading
- Call to Action Button Text
	- The text on the button
- Call to Action Button Link
	- This is where the button should link to
		- For example, if visitors are being called to register an account it might point to $main-url/register/

### Colours

This customizer section allows you to control the background colour of all pages on the website.

- Background Colour
	- The selected colour is the background colour for all pages.
	- This should update in real-time when you are editing it in the customizer.


### Site Text

This customizer section allows you to control the site-text displayed in the header and footer.

- Header Text
	- This text is displayed at the top of the header
	- By default this is the U3A phone number and e-mail address.
- Footer Text
	- This is the text displayed at the bottom of the footer
	- By default it is a small copyright section

## Announcements
> Section explaining how to create new, or edit current announcements.

Announcements are viewed as either individual announcements, all announcements, or the single most recent announcement on the homepage. As such announcements are stored as WordPress posts with the category "announcements".

### At a Glance
- Posts
- Category: announcements
### Creating an announcement
- Create a new post
- Make the title of the post the heading of the announcement
- Create any body/text of the announcement you prefer using the WordPress editor
- Add the category "announcements" to the post.
- Publish the post
- The announcement should now be displayed on the homepage (most recent announcement), in the all announcements page and be available on its own post page.
### Editing an existing announcement
- Find the post either in `/wp-admin/` or in the front-end of the site
- Select edit
- Make any appropriate changes
- Publish the edited announcement
- It should update everywhere announcements are displayed.
## Courses
> Section explaining how to create new, or edit current course pages

Courses are accessed through the "Course" page which uses the course custom template to display all courses separated by course category. As such courses are stored as WordPress posts with the category "course" and a single appropriate sub-category e.g. "history", "lifestyle", etc. A course with a leader course should have the category "course" and the sub-category "course with a leader". 

### At a Glance
- Posts
- Category: "courses"
	- Sub-category:  The subject of the course ("history") OR "course with a leader" for courses with tutors.
- Embed PDFs under "Details" blocks so they can opened/closed.
- Embed PDFs as "Files"
- **Note**: Make sure a "More" block is inserted before the PDFs / Details blocks so that users cannot see them in the excerpts.
### Creating a new course
- Create a new post
- Make the title of the post the title of the course
- Add a paragraph containing the description of the course
- Add a "More" block so that the following content is not displayed in excerpts to non-members.
- Fill the details of the course using the WordPress editor
	- Embed the course PDFs inside "Details" blocks to allow users to open/close PDF parts.
	- PDFs can be embedded using the "File" block
- Add the category "courses"
	- If the course is not tutor led, select (or create) an appropriate sub-category of course that is the courses subject. e.g. "history".
	- If the course is tutor led, select the sub-category "course with a leader".
- In order to facilitate member discussion make sure comments are enabled for these posts
- Publish the post
- The course should now be displayed in the list of courses under the appropriate sub-category heading.

### Editing an existing course
- Find the course post either in `/wp-admin/` or in the front-end of the site
- Select edit
- Make any appropriate changes
- Publish the edited announcement
- It should update everywhere announcements are displayed.

### Hiding a Course
- If a course is temporarily not on offer, but will return later we will simply un-publish the course post to hide it from the front-end of the site.
	- Edit the appropriate course post
	- In the post settings (top-right), select "switch to draft"
	- This should un-publish the course post, which hides it from the front-end.

### Removing a Course
- If a course is being removed with no plans for it to return.
- Delete the post 

## GEM Newsletters
> Section explaining how GEM newsletters are added

Assuming GEM newsletters will continue being offered via MailChimp as the current site does, the GEM Newsletter links will be added manually to the GEMs page. 

>[!TIP]
>If preferred, the GEMS newsletter can be turned into posts with the category "GEMS" and then displayed via a custom template. The prototype assumes the current hosting of GEMs is the preferred method, but this can be updated in the future.
### Adding a new GEM Newsletter
- Create and host the newsletter using MailChimp as it is currently done.
- Open the GEMS page in the WordPress editor
- Add the new GEMS newsletter directly under the heading "Previous Newsletters"
	- Format: {Date} - Your GEMS Newsletter for {Month} {Year} 
	- Everything after the - should link to the GEMS newsletter

## Local U3As
> Section explaining how other U3As information is added to the site

### At a Glance
- Posts
- Category: "Local-U3A"
	- Sub-category:  The country of the U3A, e.g. "Australia-U3A" for an Australian based local U3A.
- Fill in the table of contact information

### Creating a new course
- Create a new post
- Make the title of the post the name of the U3A
- Add a table containing:
    - Address
    - Suburb
    - Post Code
    - Region
    - Country
    - Phone
    - E-mail
    - Website
    - State
    - President
    - Secretary
    - Founded (Year Founded)
    - No. of Members
    - Description (Misc. information)
- Publish the post
- The local U3A should now be displayed in the list of U3As.

### Adding U3As to map
- SEE: TODO: Plugin link

## Plugins 
> Section overviewing the plugins in use in the prototype site.

### Contact Form 7

This is used to create the contact us form on the "Contact Us" page. 

#### Editing the Form
- The form can be edited by going to `/wp-admin/`
- Clicking on `Contact` in the left hand menu
- Selecting `edit` on the Contact Us form.
- From here you can add labels and text input fields
- More Information: [Contact Form 7 Documentation](https://contactform7.com/docs/)

### Ultimate Team Member

This is used to allow user registration and login pages. It controls the login page and user registration form.

#### Editing the User Forms
- The form can be edited by going to `/wp-admin/`
- Clicking on `Ultimate Member` in the left hand menu
- Selecting `Forms` on the from the dropdown from Ultimate Member
- From here you can edit the login and registration forms.
- More Information: [Ultimate Member Documentation](https://docs.ultimatemember.com/)


### Team Members 

This is used to create the team members cards for the Committee Support People and the Team of Committee of Management

Create the team cars
- The team cards are created and edited by going to /wp-admin 
- Click on the Teams label on left hand side 
- Click at top right next to teams title "add new"
- At add title click on it and type a name for the team then on right hand side near bottom in the Publish box click on Publish at the bottom
- Click on add member at bottom of the manage your team
- Put in team member first name, last name and role.
- Click on edit biography located below first name, then put in the person biography then when finished click update biography 
- Upload member photo by clicking on "Upload photo" located above photo link
- Click on the text box underneath photo link and paste the users profile page that was created 
- Click on "update" button located in publish box right-hand side 
-  Repeat process starting at click new member part until all of the team members are done
- Click on All teams link located on leftside menu below Teams 
- Get the shortcode for the team by copying the code 
- Go to page where to put team cards paste code
- To edit how many team cards appear per line, click on teams, then click on team name, then go to settings located near the top on right hand side then click update
- More information:https://wordpress.org/plugins/team-members/'


### Store Locator ### 
This is used to create the live u3a finder. 
Editing the stores. 
- Open google sheets 
- Go to file located on menu of left side and click on it
- Click on file and open the sheet 
- Add the local u3a locations on sheet 
- When finished click on extensions, then store locator mapper, then click on update to update map.   
- For more information go to https://en-au.wordpress.org/plugins/wp-store-locator/ 