# Aqua X Volt

A Discord bot built with discord.js 13. The entry point loads commands and event listeners from separate folders and connects to MongoDB through Mongoose.

## Running locally

1. Install Node.js and run `npm install` in the repository root.
2. In [index.js](index.js), replace the values assigned to `token` and `dbUrl` with `process.env.DISCORD_TOKEN` and `process.env.MONGODB_URI`. Set both variables in your local environment using your own Discord bot and MongoDB database.
3. Run `node index.js`. The package has no start script.

## Finding the code

The [handlers](handlers) load the files in [commands](commands) and [events](events). To follow a user interaction, start with the event listener and then look up the command it invokes. The [model](model) folder contains the database models.
