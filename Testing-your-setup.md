# Why test your setup?

You followed all of the instructions in the "Setting Up Your Work Environment" on the Home page. {link} How do you know whether it is all ready to go? Maybe it has been a while since you originally set it up. This page lists a few simple tasks to do to check to make sure all is ready.

## Testing your GitHub account

### Do you have an account? 

Log in to GitHub. 

If you can't log in, create a GitHub account. {link}

### Are you set up for 2 Factor Authentication (2FA)?

{How test}

If you are not, {instructions about what to do to set it up.}

### Are you connected to Angular and Expert Support? 

Go to your profile. In the left column, check to see if you have the Angular and Expert Support logos under "Organizatons". 

If you aren't in Expert Support, send a Slack message to @kapunahelewong to request adding you. If you aren't in Angular, send a Slack message to ?? to request adding you.

## Testing your Angular permissions.

### Did you sign the "Contributor License Agreement" with Google?

{How test}

If you have not signed yet, {do this}.

### Are you in the right group(s) for access to Angular doc?

{How test}

## Testing your local installations

In Terminal, do
* yarn -v

{What should it return to pass this test?}

* git -v

{What should it return to pass this test?}

* more .gitconfig

It should return

[user]
    email = *the email address attached to your GitHub account*
    name = *your name*
[core]
    editor = *the editor you want to use for squashing. e.g. nano, vi, emacs, ...*

