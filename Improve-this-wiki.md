## Things to do to make this wiki better.

### Edit: Getting Started and Testing Your Setup

Both need an edit. Numbering doesn't start/stop correctly and graphics would be better if aligned with the hanging indent of text above (not left margin). Font for UI labels? 

### Separate: Getting Started

Separate into multiple pages with the same title prefix. Something like this:

Getting Started: Overview
Getting Started: Set up your GitHub account
Getting Started: Set up Git 
Getting Started: Set up yarn and npm
Troubleshooting: Testing your setup

Reason: 
* It's pretty long
* Someone might need to come back and just reconfigure Git or yarn. They probably won't need to set up their GitHub account again. 
* It's useful to separate what any contributor would need to do (git, yarn, npm) from sections that have more ESI-specific details (account setup)
* We might add other team-specific stuff, such as calendar, slack, and hangouts accounts and setup.


JF 01/16/18: We need to figure out how to better integrate the public information with ESI-specific details, doc-specific details, and other notes that help those of us who are new and may need more details than what is in the public information. We need to do this in a way that doesn't duplicate key details in the public information. Public includes: [Contributing to Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md), [Building and Testing Angular](https://github.com/angular/angular/blob/master/docs/DEVELOPER.md)

### Titles - Gerund versus active 

_Jennifer, please confirm that these are worth doing, or delete them._

-[] Change gerunds in titles to active voice verbs. (E.g. "Getting drafts reviewed" `->` "Ask to have your draft reviewed"
> This is a generally good practice in situations where there are steps in a process.

> I notice that gerunds are overused in the current docs, so we might need to sell the idea to the Angular team that it is generally a good practice.  e.g. [Contributing to Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md)

JF response: Hmm. I like active (set up) when it's very specifically something that a user must do, in this order, as shown in the navigation. I like gerunds (setting up, troubleshooting, testing) when it's used more as look-up information, specific to a user's particular task at hand and the navigation is offer options for actions, not mandating a flow. 

### Titles - Angular style

-[] Fix page titles to conform to the author's style guide for Angular.
> I think we are inconsistent now. I'm not sure which is right for page titles in the guide.

### Images: relative URL

I couldn't figure out how to make relative URLs work, so I used full URL for all images. I looked at some GitHub wiki help, but I wasn't able to get the syntax right for relative URLs. 

