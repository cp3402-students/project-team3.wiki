Overview
- Introduction
	- We are Team 3
	- This is an explanation of our chosen workflow and a demonstration. 
- Comparison of potential workflow options and the choices we made
	- Discord & Trello Integration
		- We chose Discord and Trello simply for familiarity for the whole team. We didn't want to the tools we use to communicate to be unknown and cause miscommunication.
		- Trello and Discord have no simple integration - they both just use their APIs and webhooks to integrate. There are tools offered that handle creating simple workflows from the two APIs/Webhooks such as Zapier and Pipedream.
		- We went with Zapier simply because it offered a more out of the box solution for what we wanted - sending messages for completed cards. However, if we were to begin again, we would try Pipedream as it seems a little easier for customising.

	- Local Environments
		- We figured the project should work with any local development environment so we allowed any local development environment. In case someone's environment was having issues we created documentation for setting up a quick and easy Docker local development environment that we "officially" support - i.e. will create documentation for fixing issues if they arise.

	- AWS vs Digital Ocean
		- The group had experience with both for the first assignment. For our purposes (hosting two servers) they are fairly identical in what they offer.
		- We went with Digital Ocean as the AWS trial plan with better servers might have run out before the sites were marked.

	- CI/CD: 
		- CircleCI, TravisCI, etc. -> Went with GitHub Actions as it keeps everything in one place and doesn't require us to integrate an outside CI/CD tool into our workflow. The extra features of something like CircleCI or TravisCI doesn't matter considering we are only interested in automating the transfer of a branch of the repository to a server. 

	- Documentation
		- Following the above principle of keeping everything in one place as much as possible, we used GitHub Wiki for our documentation rather than including it in the repository.

- Workflow
	- Meet with client
		- They decided they want Green as the header colour

	- Stand-up Meeting
		- Create the card (start of demo)
		- Assign a person (who is doing the start of demo)

	- Go to IDE
		- Checkout dev
		- pull
		- Change primary and secondary theme colours to be greens (paste in Discord so we have the hex values (add to documentation later))
		- commit
		- push
		- checkout stage
		- merge
		- push
		- etc

	- Show Discord Integration of build and deploy

	- Show cached version of staging with the original colours
		- Refresh
		- Show green

	- Pull Request to Main
		- Accept PR
		- Show update on main.

	- Go to Theme.md
		- Change the style guide with the appropriate hex colours
		- Mention the images are now out of date. This is a new card to be created and worked on. (Don't have to do re-create the images in the demo, but maybe make the card.)

	- Fin.
- Thanks for watching, etc.
- Fin.