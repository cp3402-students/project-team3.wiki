## Overview
This document outlines our theme and how to continue development of the theme.

From the sample file:
>This page should help a new developer to continue developing your theme. Include relevant information about what features your theme has, files that would need editing, design decisions, colours, etc. You do not need to produce a serious design document or reproduce basic details about WordPress theme development, only what is specific to your theme.

## U3A Style Guide
> Section explaining any design decisions made about the U3A project.
> What colours? What font-families? etc.
### Theme Colours

#### Main
These are the primary colours of the theme. We went with a light blue background to reduce eye strain and increase contrast.

[<img src="./design/u3a-primary-colors.png" width="650"/>](./design/u3a-primary-colors.png)

- **\#067325;** - Primary colour
	- header/footer background
	- primary-button background

- **\#067325;** - Secondary colour
	- secondary-button outlines

- **\#E2ECFF** - The primary background colour
	- all page backgrounds

- **\#FFFFFF** - Tertiary colour
	- primary-button outlines
	- Used to create more contrast between primary and background primary
#### High Contrast
These colours are to be used to draw attention anywhere the primary colours are used. 
e.g. header CTA, homepage CTA, etc.

[<img src="./design/u3a-contrast-colors.png" width="550"/>](./design/u3a-primary-colors.png)

- **\#E1631F** - Dark contrast colour
	- header CTA button

- **\#FEE199** -  Medium contrast colour
	- contact information in header

- **\#F7FF86** - High contrast colour
	- taken from the original U3A Online logo

## Theme Design Process
> Section detailing the design process followed in this project.  
> (Assume we were going to create a second theme for a second client - what is the process?)  

1. Review all current content and material provided.
2. Create initial drafts of theme layouts in Figma
	- Figma links are accessed via the Discord #resources-and-links (I would directly link here if this were a private Design Document)
3. Review the proposed designs as a team
4. Finalise a general design
	- This can be a single page or multiple, but the goal should be to have all team members on the same page about the general design direction of the theme before development begins
	- The finalised design is still subject to change in the development process as we iterate through the processes
5. Begin theme development
	- Commit the starter theme ([underscores](https://underscores.me/))
	- Development Workflow ( for more see: [Deployment Documentation](Deployment.md))
		- `dev` branch
			- Any changes made to the theme that are not ready for testing on the staging server
		- `stage` branch
			- Once the changes are ready to be tested on the staging server merge `dev` into `stage` 
			- The GitHub runner will automatically build and deploy `stage` to the staging server
		- `main` branch
			- Once the development code has been tested on staging create a pull request to merge `stage` into `main`.
				- Make the request reviewer another team member
				- This is the place to document any changes that still need to be made before the request can be approved.
			- Once the request is approved the GitHub runner will automatically build and deploy `main` to the production server. 

## File Overview
> Section explaining files specific the this theme, not generally to WordPress or underscores.
### Example File Name
- File description
- What should this file be used for?
- What is in this file?
- etc

### style.css
#### Description
As we aren't using any CSS pre-processor all styling is done inside style.css. Any styling not part of the initial underscores style.css should be added under the comment containing "u3a custom". 

From there it is a matter of adding any styling under the appropriate sub-comment, e.g. Global, Header, etc.

#### File Layout
There are two sections (find via comment of heading) relevant for our theme development.
1. \# Variables
	- This contains all variables for use throughout the theme. e.g. primary-website-colour, etc.
2. \# u3a Custom
	- This heading contains all styling, sorted by sub-heading comments. 

### template-tags.php
#### Description
Controls the custom template tags from the theme and from underscores.

#### File Use
##### `post_thumbnail()` as part of the Hero Section
- By default the `post_thumbnail` function enables support for featured images of pages and posts.
- Our theme extends this by using the post thumbnail on the homepage as part of the hero section.
	- If the page is the frontpage
		- We use the featured image as the call to action sections background.
		- We add the most recent announcement section below the post thumbnail

### page-courses.php
#### Description
This is a custom page template for any page with the $slug "courses".

#### File Use
- This should be used to handle any additional templating for displaying all courses
- Current Use:
	- Displays all courses separated by sub-categories subjects.
	- If the user is a member it allows them to click "View Course" otherwise it displayed a call to action for the user to sign-up.

### course.php
#### Description
This is a custom template for any post with the category "course". 
#### File Use
- The file removes pagination for clicking to the next post.
- The page hides the author and date published information.
