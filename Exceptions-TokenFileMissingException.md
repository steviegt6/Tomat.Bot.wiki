# TokenFileMissingException
Exception thrown when `token.txt` is not found in the root directory where `TomatBot.exe` is located. TomatBot does not use environment variables but instead searches for a `token.txt` file to get the token from, which is excluded (ignored) by git. Create a `token.txt` file in your build directory and paste your token inside to test bot features.

### TokenFileMissingException `Message`:
> token.txt file not found!

> You'll have to supply the program with your own token.txt file containing only your bot's token and place this in the same folder as the bot's generated .exe file.
 This allows the bot to stay open-source and open for contributions.