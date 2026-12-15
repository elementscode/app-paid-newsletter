![Paid Newsletter: The writer's dashboard with free subscribers, paid subscribers, monthly revenue and a table of subscribers.](.github/paid-newsletter.png)

# Paid Newsletter

An open source paid newsletter for a writer, with free and paid subscriptions by card, a teaser on paid posts, markdown posts the writer schedules, and an email to every subscriber. Use the paid newsletter as it is, or ask an AI agent such as Claude Code for each change your writing needs.

**[Run the paid newsletter on your machine](https://elements.dev/apps/paid-newsletter)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Free and paid plans.** A reader subscribes with an email address, free or paid. A paid plan is billed monthly by card through Stripe.
- **Paid post teaser.** A reader without a paid plan sees the opening of a paid post and a prompt to subscribe. A paid subscriber reads the post in full.
- **Markdown editor.** The writer types a post in markdown and sees a preview of the formatted post. The post has its own address.
- **Scheduled posts.** The writer saves a draft, publishes a post now, or picks a date and time. A scheduled post goes out within a minute of that time.
- **Email to subscribers.** Each published post is emailed to every subscriber who has email turned on. Every email has a one-click unsubscribe link.
- **Subscriber dashboard.** The writer sees the free and paid subscribers, the monthly revenue and a table of every subscriber with a filter by plan.

## Elements

You continue building the paid newsletter with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This paid newsletter is built with these parts of Elements:

- **Sign-in and sessions.** The writer signs in with a password. A reader signs in with a link sent by email.
- **Live tables.** The subscriber dashboard shows each new subscriber and plan change on the writer's open screen.
- **Jobs and cron.** One job sends each email. A schedule publishes due posts every minute and ends complimentary plans each day.
- **Email.** The welcome email, the sign-in link email and the post email.
- **RPC functions.** The browser calls server functions directly, such as the function that starts a Stripe checkout.
- **Migrations.** SQL files define the tables and the sample posts and subscribers, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
