Prerequisites:

1. [Create a Heroku Account](http://heroku.com/)

# Deploying to Heroku

## The Easy Way

Open this link **in a new tab**.

[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy?template=https://github.com/phaxio/phax_machine)

Fill in the App Name field with a name of your choosing. This will be the app's subdomain on Heroku, e.g. `APP-NAME.herokuapp.com`. We'll cover setting up a custom domain later. Keep this tab open, and skip to the next section.

## Manually

1. Install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli).
2. Log into your Heroku account using the CLI: `heroku login`
3. Clone the PhaxMachine repository: `git clone https://github.com/phaxio/phax_machine.git && cd phax_machine`
4. Create the app on Heroku: `heroku apps:create APP-NAME` (See the last paragraph under "The Easy Way" if unclear about what APP-NAME is)
5. Push the code to Heroku: `git push heroku master`

