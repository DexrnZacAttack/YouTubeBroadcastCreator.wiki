Welcome to the YouTubeBroadcastCreator wiki!

# Quick Setup
> [!NOTE]
> If you have already followed the instructions from the README, you may skip to step 4.

1. Install .NET 10
2. Download the latest release for your OS and architecture from [GitHub Releases](https://github.com/DexrnZacAttack/YouTubeBroadcastCreator/releases)
3. Extract the ZIP file
4. Follow the instructions [here](https://github.com/DexrnZacAttack/YouTubeBroadcastCreator/wiki/Getting-the-Google-Cloud-project-secrets) for setting up a Google Cloud project, download the 'secrets.json' and move it into the same directory as the YouTubeBroadcastCreator exec.
5. Open a terminal in the same folder as YouTubeBroadcastCreator(.exe) previously found within the zip file
6. Create a stream file template by running `(./)YouTubeBroadcastCreator(.exe) create-template` (optionally, pass `-p <path>` to specify the location to place the new template file.
7. Edit this file to be just the way you want, then rename it from `profile.template.json` to `profile.json`
8. Authenticate via running `(./)YouTubeBroadcastCreator(.exe) auth interactive --auth-identifier <a unique name for what channel should host this stream>`
   - This will open your web browser to authenticate you
   - In the future, I intend on trying to figure out full CLI authentication via a web link, but it doesn't seem like Google supports this anymore.
9. When you're ready to stream, run `(./)YouTubeBroadcastCreator(.exe) broadcast create --auth-identifier <the identifier for the channel to host on>` (optionally, pass `-efc` to evaluate `$cmd[]` command strings found inside the title and description)
