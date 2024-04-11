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

At the top of the homepage an image will be displayed with a call to action section displayed over it. This is part of the U3A theme is editable in the WordPress Theme Customizer.

### At a Glance ( What is available for editing in the customizer? )
- Site Identity
	- The Logo displayed in the header
	- The tagline displayed in the header
	- The site icon (the icon in the browser tab)
- Homepage Control
	- Member call to action
	- Logged-in non-member call to action
	- Visitor call to action
- Colors
	- Background Colour
		- The background colour of pages on the site.
- Site Text
	- The information displayed in the header 
		- Phone number, email, etc.

## Announcements
> Section explaining how to create new, or edit current announcements.

Announcements are viewed as either individual announcements, all announcements, or the single most recent announcement on the homepage. As such announcements are stored as WordPress posts with the category "announcement".

### At a Glance
- Posts
- Category: announcement
### Creating an announcement
- Create a new post
- Make the title of the post the heading of the announcement
- Create any body/text of the announcement you prefer using the WordPress editor
- Add the category "announcement" to the post.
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

#### At a Glance
- Posts
- Category: "course"
	- Sub-category:  The subject of the course ("history") OR "course with a leader" for courses with tutors.
### Creating a new course
- Create a new post
- Make the title of the post the title of the course
- Fill the details of the course using the WordPress editor
	- Embed the course PDFs separated by dividers to allow users to open/close PDF parts.
- Add the category "course"
	- If the course is not tutor led, select (or create) an appropriate sub-category of course that is the courses subject. e.g. "history".
	- If the course is tutor led, select the sub-category "course with a leader".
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



