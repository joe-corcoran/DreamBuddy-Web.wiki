# Users

***

## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

_When I'm on the /signup page:_
* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the sign-up form.
* So that I can seamlessly access the site's dream journaling functionality.

### When I enter invalid data on the sign-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
* So that I can try again without needing to refill forms I entered valid data into.

## Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

_When I'm on the /login page:_
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the login form.
* So that I can seamlessly access my dream journal and insights.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest.

_When I'm on either the /signup or /login pages:_
* I can click on a Demo User button to log me in and allow me access as a normal user.
* So that I can test the dream journaling features and functionality without needing to create an account.

## Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

_While on any page of the site:_
* I can log out of my account and be redirected to the login page.
* So that I can easily log out to keep my dream journal secure.

***

# 1. Dream Calendar & Journal

## Quick Dream Entry
As a logged in user, I want to be able to quickly record dreams from the home page.
_When I'm on the / (home) page:_
* I can access a quick journal entry form
* I can write dream content and mark if it was lucid
* I can save the dream which automatically adds it to my calendar
* So that I can easily record dreams as soon as I wake up

## Create Dream Entry
As a logged in user, I want to be able to record new dreams.

_When I'm on the /dreams/new page:_
* I can write and submit a new dream entry with content and mark if it was lucid.
* I can see automatically generated tags based on my dream content.
* I can add custom tags to my dream entry.
* So that I can document and organize my dreams effectively.

## Viewing Dreams
As a logged in user, I want to be able to view my dream entries.

_When I'm on the /dreams page:_
* I can view my dreams organized in a calendar format.
* I can click on any date to see the full dream details.
* I can see which dreams were lucid dreams clearly marked.
* So that I can track and review my dream history.

## Updating Dreams
As a logged in user, I want to be able to edit my dreams by clicking an Edit button.

_When I'm on the /dreams/:id page:_
* I can click "Edit" to make changes to dreams I have recorded.
* I can update the dream content, lucid status, and tags.
* So that I can correct or add details to my dream records.

## Deleting Dreams
As a logged in user, I want to be able to delete my dreams.

_When I'm on the /dreams/:id page:_
* I can click "Delete" to permanently remove a dream entry.
* So that I can remove dreams I no longer want to keep in my journal.

## Calendar View
As a logged in user, I want to see all my dreams organized in a calendar.
_When I'm on the /calendar page:_
* I can view a monthly calendar with color-coded tag indicators for each dream
* I can see lucid dreams marked with a special indicator
* I can use the tag legend to filter dreams by theme/tag
* I can navigate between months using arrows
* So that I can visualize my dream patterns and find specific dreams easily

## Dream Details
As a logged in user, I want to access comprehensive dream information.
_When I'm on the /calendar/:id page:_
* I can see expandable sections for dream content, dreamscape, and interpretations
* I can navigate between days using arrows
* I can access all dream-related information in one place
* So that I can view and manage all aspects of a dream entry

## Generate Insight from Calendar
As a logged in user, I want to generate insights directly from the calendar view.
_When I'm on the /calendar/:id page:_
* I can click "Generate Insight" in the interpretations section
* I can select an interpretation category
* I can generate an AI-powered insight for the current dream
* So that I can easily analyze individual dreams

## Generate Dreamscape from Calendar
As a logged in user, I want to create dreamscapes directly from the calendar view.
_When I'm on the /calendar/:id page:_
* I can click "Generate Dreamscape" in the dreamscape section
* I can generate an AI image based on the dream content
* I can preview and save the generated image
* So that I can visualize my dreams immediately after reviewing them

***


# 2. Dream Insights
## Generate Insights
As a logged in user, I want to be able to generate insights from my dreams.

_When I'm on the /insights/new page:_
* I can select one or more dreams to analyze.
* I can choose the type of insight (spiritual, emotional, actionable, lucid, practical).
* I can generate AI-powered insights about my selected dreams.
* So that I can gain deeper understanding of my dream patterns.

## Viewing Insights
As a logged in user, I want to be able to view my dream insights.

_When I'm on the /insights page:_
* I can view all my generated insights organized by category.
* I can filter insights by date range and type.
* I can see which dreams are connected to each insight.
* So that I can review and reflect on the patterns in my dreams.

## Updating Insights
As a logged in user, I want to be able to edit my insights.

_When I'm on the /insights/:id page:_
* I can modify the content of any insight.
* I can change the category of an insight.
* I can add or remove dreams associated with the insight.
* So that I can refine and expand upon the AI-generated analysis.

## Deleting Insights
As a logged in user, I want to be able to delete my insights.

_When I'm on the /insights/:id page:_
* I can click "Delete" to permanently remove an insight.
* So that I can remove insights that are no longer relevant.


***


# 3. Dreamscapes

## Generate Dreamscapes
As a logged in user, I want to be able to create visual representations of my dreams.

_When I'm on the /dreamscapes/new page:_
* I can select a dream to visualize.
* I can generate an AI image based on my dream content.
* I can preview the dreamscape before saving.
* So that I can have visual records of my dreams.

## Viewing Dreamscapes
As a logged in user, I want to be able to view my dreamscape gallery.

_When I'm on the /dreamscapes page:_
* I can view all my dreamscapes in a gallery format.
* I can see which dream each dreamscape is associated with.
* I can view dreamscapes in full-screen mode.
* So that I can visually explore my dream history.

## Updating Dreamscapes
As a logged in user, I want to be able to regenerate dreamscapes.

_When I'm on the /dreamscapes/:id page:_
* I can modify the generation parameters.
* I can regenerate the image with updated settings.
* So that I can get a more accurate visual representation of my dream.

## Deleting Dreamscapes
As a logged in user, I want to be able to delete my dreamscapes.

_When I'm on the /dreamscapes/:id page:_
* I can click "Delete" to permanently remove a dreamscape.
* So that I can manage my gallery and remove unwanted images.


# 4 Dream Buddy Character

## View Current Character
As a logged in user, I want to see my evolving dream buddy character.
_When I'm on the / (home) page:_
* I can see my current character's animation
* I can view my streak count and happiness level
* I can see how many days until next evolution
* So that I can track my dream journaling progress visually

## Character Evolution
As a logged in user, I want my character to evolve as I maintain my streak.
_When I log dreams consistently:_
* I can see my happiness bar increase with each daily entry
* I can see my character evolve at specific streak milestones
* I can view my progress towards the next evolution stage
* So that I have motivation to maintain my dream journaling habit

## View Evolution Stages
As a logged in user, I want to understand the character evolution system.
_When I'm on the /evolution page:_
* I can see all possible character stages
* I can view the requirements for each evolution
* I can preview different character animations
* So that I can understand my progress goals

## Streak Management
As a logged in user, I want to maintain my journaling streak.
_When I'm on the / (home) page:_
* I can see when I need to log my next dream
* I receive notifications if I haven't logged a dream
* I can see my current streak status
* So that I don't break my character's evolution progress